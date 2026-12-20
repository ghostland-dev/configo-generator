# Generators

Every generator starts with an **environment** (development, test or production) that changes defaults such as dependency installation, replica counts or caching.

!!! tip
    Generated files are a solid starting point. Review them before production use, especially secrets, resource limits and TLS settings.

## Dockerfile

| Option | Effect |
|--------|--------|
| Base image | `FROM` image, for example `node:18` |
| Working directory | `WORKDIR` |
| Port | `EXPOSE` |
| Custom commands | Extra `RUN` lines |
| Multi-stage build | Separate build and runtime stages for a smaller image |
| Install dev dependencies | Keep development dependencies (useful in development) |

## Docker Compose

| Option | Effect |
|--------|--------|
| Service name, image, port | The main service |
| Domain + Use Traefik | Adds Traefik routing labels for the domain |
| Add PostgreSQL | Adds a `postgres` service with a named volume |
| Add Redis | Adds a `redis` service |

## Kubernetes

| Option | Effect |
|--------|--------|
| Application name, image, replicas, port | `Deployment` and `Service` |
| Use Ingress + domain | `Ingress` for the domain |
| Use PVC | `PersistentVolumeClaim` mounted in the pod |
| Use ConfigMap | `ConfigMap` loaded as environment variables |
| Use Secrets | `Secret` loaded as environment variables |

## Ansible

| Option | Effect |
|--------|--------|
| Host pattern, remote user | Play target and `remote_user` |
| Install Nginx / Node.js / Docker | One task block per tool |
| Setup firewall | UFW rules for SSH, HTTP and HTTPS |
| Setup monitoring | Installs Prometheus Node Exporter |

## Backup script

| Option | Effect |
|--------|--------|
| Backup type | Full or incremental archive |
| Source / backup directories | What to save and where |
| Retention days | Older archives are deleted |
| Database type | Adds a `pg_dump`, `mysqldump`, `mongodump` or Redis snapshot step |

## Web server

| Option | Effect |
|--------|--------|
| Server type | nginx, Apache or Caddy syntax |
| Server name, port, root directory | Virtual host basics |
| Enable SSL | HTTPS listener and certificate paths |
| Enable PHP | PHP-FPM handler |
| Use HTTP/2 | HTTP/2 on the TLS listener |
| Enable caching | Cache headers for static assets |
