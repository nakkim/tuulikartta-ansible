# Tuulikartta Server

An Ansible role for deploying and managing the Tuulikartta weather observation application server. It provisions a CentOS 10 host with Docker, deploys the application container, installs Nginx as a reverse proxy behind the Hetzner load balancer (which terminates TLS), and sets up automated wind-data processing via cron.

## Requirements

- Ansible 2.10 or higher
- Target system: CentOS 10 (or compatible RHEL-based distro with `dnf`)
- Python 3 on the target host
- SSH access as `root` (or a user with `become` privileges)
- Ansible collections:

```bash
ansible-galaxy collection install community.docker
# Only for dns.yml. Version 5.4.0 or newer; current versions need ansible-core 2.19 and Python 3.11 or newer
ansible-galaxy collection install hetzner.hcloud
```

## Architecture

```
Internet
  │
  ├── :80  ──► Hetzner load balancer  ──► redirect to HTTPS
  └── :443 ──► Hetzner load balancer  ──► TLS termination
                                   │
                         private network, HTTP :80
                                   │
                              Nginx (host)
                                   │
                              proxy_pass http://127.0.0.1:8080
                                   │
                         tuulikartta-server container
                         (binds 127.0.0.1:8080, serves /var/www/html/data)
```

- **Hetzner load balancer** owns the public ports 80 and 443, terminates TLS, and redirects HTTP to HTTPS. The TLS certificate is managed in Hetzner, not on the servers.
- **Nginx** runs on each host, listens on port 80 of the private network, and reverse-proxies to the app container.
- **tuulikartta-server** Docker container serves the wind-data web application on `127.0.0.1:8080`.
- **tuulikartta-processor** Docker container runs every minute via cron (as the `runner` user), fetches and processes weather observation data, and writes results to `/data/processed`.

## What This Role Does

1. **User & group management** — creates the `runner` user (UID 4200 / GID 3600) used for cron jobs
2. **Directory setup** — creates `/data/processed` for processed wind data
3. **Docker installation** — installs Docker CE, the Compose plugin, and the Python Docker SDK
4. **Container deployment** — pulls and starts `tuulikartta-server` (bound to `127.0.0.1:8080`) with `/data/processed` mounted
5. **Cron job** — runs `tuulikartta-processor` every minute as `runner`
6. **System hardening** — disables and removes unnecessary services (`rpcbind`, `nfs-server`)
7. **Nginx** — installs Nginx and deploys the reverse-proxy vhost that receives HTTP from the load balancer

## Role Variables

### `roles/tuulikartta_server/vars/docker-images.yml` — container image versions

| Variable                      | Value                                    |
| ----------------------------- | ---------------------------------------- |
| `tuulikartta_server.image`    | `docker.io/nakkim/tuulikartta-server`    |
| `tuulikartta_server.tag`      | `v1.0.2`                                 |
| `tuulikartta_processor.image` | `docker.io/nakkim/tuulikartta-processor` |
| `tuulikartta_processor.tag`   | `v1.0.0`                                 |

### `roles/tuulikartta_server/vars/users.yml` / `roles/tuulikartta_server/vars/groups.yml`

- **runner** user: UID 4200, primary group `runner` (GID 3600), secondary group `wheel`

## Pre-flight Checklist

1. Point the domain's A and AAAA records to the load balancer (see [DNS Records](#dns-records)).
2. Edit `roles/tuulikartta_server/vars/docker-images.yml` — pin the image tags you want to deploy.
3. Edit `inventories/production/hosts.yml` — add your server's IP or hostname.

## Inventory Setup

```yaml
# inventories/production/hosts.yml
---
all:
  children:
    tuulikartta_servers: # all hosts are identical
      hosts:
        203.0.113.10: # replace with your server IP
        # 203.0.113.11:
```

## Running the Playbook

```bash
ansible-playbook \
  --private-key ~/.ssh/your_key \
  --inventory inventories/production/hosts.yml \
  --user root \
  --ask-vault-pass \
  tuulikartta-server.yml
```

To run only a specific part of the role use tags or limit to specific tasks. To do a dry-run first:

```bash
ansible-playbook \
  --private-key ~/.ssh/your_key \
  --inventory inventories/production/hosts.yml \
  --user root \
  --check \
  tuulikartta-server.yml
```

## Managing Notifications

`notifications.yml` inserts rows into the app's `notifications` table on every server (each server has its own database). Copy `notification-data/data.yml`, edit the rows, then run:

```bash
ansible-playbook \
  --private-key ~/.ssh/your_key \
  --inventory inventories/production/hosts.yml \
  --user root \
  -e @notification-data/your-file.yml \
  notifications.yml
```

To remove all rows, add `-e notifications_clear=true`. The playbook asks for confirmation; add `-e notifications_clear_confirmed=true` to skip it. Combined with a data file, clearing runs first, so the file replaces all rows.

## DNS Records

`dns.yml` sets the A and AAAA records of `tuulikartta.info` and `www.tuulikartta.info` in Hetzner DNS (Hetzner Console). They point at the load balancer. The playbook runs on the control machine and calls the Hetzner Cloud API, so it needs no inventory or SSH key.

Create a read/write API token in the Hetzner Console project that owns the zone, and store it vault-encrypted as `hcloud_token` in `group_vars/all.yml`:

```bash
ansible-vault encrypt_string --prompt --name hcloud_token
```

The token also gives access to the servers and the load balancer of that project. Then run a dry-run first:

```bash
ansible-playbook --ask-vault-pass --check dns.yml
ansible-playbook --ask-vault-pass dns.yml
```

The records and addresses are in the `vars` of `dns.yml`. Each record set (name + type) is replaced as a whole. Record sets not listed there (NS, SOA) are not touched.

## Load Balancer Targets

`load-balancer.yml` adds a label selector target to the Hetzner load balancer: every server with the label `tuulikartta-ansible` receives traffic, over the private network. It uses the same `hcloud_token` as `dns.yml`. Set `load_balancer_name` in the playbook to the name shown in Hetzner Console, then run it once:

```bash
ansible-playbook --ask-vault-pass --check load-balancer.yml
ansible-playbook --ask-vault-pass load-balancer.yml
```

To add a server:

1. Attach it to the private network in Hetzner Console.
2. Add it to `inventories/production/hosts.yml` with `nginx_listen_address` set to its private IP.
3. Run `tuulikartta-server.yml`, then `notifications.yml` (a new server has an empty database).
4. Set the label last, so the load balancer sends no traffic to a server that is not ready: `hcloud server add-label <server> tuulikartta-ansible=` (or in Hetzner Console).

To take a server out, remove the label: `hcloud server remove-label <server> tuulikartta-ansible`.

## Files Structure

```
.
├── ansible.cfg
├── tuulikartta-server.yml              # playbook: role and postgres on all servers
├── notifications.yml                   # playbook: insert or remove notification rows
├── dns.yml                             # playbook: DNS records in Hetzner DNS
├── load-balancer.yml                   # playbook: load balancer targets by server label
├── notification-data/
│   └── data.yml                     # example notification rows
├── group_vars/
│   └── tuulikartta_servers.yml         # load balancer addresses, postgres credentials (password vault-encrypted)
├── inventories/
│   └── production/
│       └── hosts.yml                   # all servers
└── roles/
    └── tuulikartta_server/
        ├── defaults/
        │   └── main.yml                # (empty — all config lives in vars/)
        ├── files/
        │   └── docker-daemon.json      # Docker daemon settings
        ├── handlers/
        │   └── main.yml                # reload nginx, reload systemd, restart docker
        ├── meta/
        │   └── main.yml
        ├── tasks/
        │   ├── main.yml                # top-level task orchestration
        │   ├── cron/
        │   │   └── main.yml            # tuulikartta-processor cron job
        │   ├── directories/
        │   │   └── main.yml            # /data/processed creation
        │   ├── docker/
        │   │   ├── main.yml
        │   │   ├── install-docker.yml  # Docker CE + SDK install
        │   │   ├── daemon-settings.yml # Docker daemon config
        │   │   └── docker-containers.yml # docker network, pull & run tuulikartta-server
        │   ├── packages/
        │   │   └── main.yml            # system packages
        │   ├── postgres/
        │   │   └── main.yml            # postgres container + prisma migrations
        │   ├── system/
        │   │   └── main.yml            # disable unused services
        │   └── users/
        │       ├── main.yml
        │       ├── add-required-groups.yml
        │       └── add-users.yml
        ├── templates/
        │   └── nginx-tuulikartta-lb.conf.j2 # Nginx reverse proxy vhost behind the load balancer
        ├── tests/
        │   ├── inventory
        │   └── test.yml
        └── vars/
            ├── docker-images.yml       # image names and tags
            ├── docker-packages.yml     # Docker CE package list
            ├── groups.yml              # system groups
            ├── packages.yml            # system packages
            └── users.yml               # system users
```

## Dependencies

None. The role has no dependencies on other roles.

## License

MIT

## Author Information

Maintained as part of the Tuulikartta project.
