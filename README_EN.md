# VPS Docker Templates

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CG-spring/vps-docker-templates.svg?style=flat-square)](https://github.com/CG-spring/vps-docker-templates/stargazers)

> Ready-to-use `docker-compose` templates for self-hosted services — deploy your own cloud drive, blog, password manager, media server and more with one command.

**中文** | **[English](README_EN.md)**

---

## Table of Contents

- [Quick Start](#quick-start)
- [Cloud Storage](#cloud-storage)
- [Blog / CMS](#blog--cms)
- [Password Management](#password-management)
- [Media Server](#media-server)
- [Developer Tools](#developer-tools)
- [Monitoring & Alerting](#monitoring--alerting)
- [Recommended Resources](#recommended-resources)
- [License](#license)

---

## Quick Start

### Install Docker

```bash
curl -fsSL https://get.docker.com | bash
systemctl enable docker && systemctl start docker
```

### Use a Template

```bash
# Clone the repo
git clone https://github.com/CG-spring/vps-docker-templates.git
cd vps-docker-templates

# Pick a service and start it
cd nextcloud && docker-compose up -d
```

> Tip: every subfolder is a standalone stack. Inspect the `docker-compose.yml` and change passwords/ports before going public.

---

## Cloud Storage

### Nextcloud — private cloud drive

```yaml
version: '3'
services:
  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: nextcloud
      MYSQL_DATABASE: nextcloud
    volumes:
      - db:/var/lib/mysql

  app:
    image: nextcloud
    restart: always
    ports:
      - 8080:80
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: root
      MYSQL_PASSWORD: nextcloud
    volumes:
      - nextcloud:/var/www/html
    depends_on:
      - db

volumes:
  db:
  nextcloud:
```

### Alist — unified drive list

```yaml
version: '3'
services:
  alist:
    image: xhofe/alist:latest
    container_name: alist
    restart: always
    ports:
      - "5244:5244"
    volumes:
      - ./data:/opt/alist/data
```

### MinIO — S3-compatible object storage

```yaml
version: '3'
services:
  minio:
    image: minio/minio
    container_name: minio
    restart: always
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: admin
      MINIO_ROOT_PASSWORD: password123
    volumes:
      - ./data:/data
    command: server /data --console-address ":9001"
```

---

## Blog / CMS

### WordPress

```yaml
version: '3'
services:
  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: wordpress
      MYSQL_DATABASE: wordpress

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - "80:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress:/var/www/html

volumes:
  wordpress:
```

### Ghost — modern blog

```yaml
version: '3'
services:
  ghost:
    image: ghost:latest
    restart: always
    ports:
      - "2368:2368"
    environment:
      url: https://your-domain.com
    volumes:
      - ghost:/var/lib/ghost/content

volumes:
  ghost:
```

### Typecho — lightweight blog

```yaml
version: '3'
services:
  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: typecho
      MYSQL_DATABASE: typecho

  typecho:
    image: joyqi/typecho:latest
    restart: always
    ports:
      - "80:80"
    environment:
      TYPECHO_DB_HOST: db
      TYPECHO_DB_USER: root
      TYPECHO_DB_PASSWORD: typecho
      TYPECHO_DB_NAME: typecho
```

---

## Password Management

### Bitwarden (Vaultwarden)

```yaml
version: '3'
services:
  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    restart: always
    ports:
      - "80:80"
    environment:
      - SIGNUPS_ALLOWED=true
      - INVITATIONS_ALLOWED=true
    volumes:
      - ./data:/data
```

> Remember to set `SIGNUPS_ALLOWED=false` after creating your account.

---

## Media Server

### Jellyfin

```yaml
version: '3'
services:
  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    restart: always
    ports:
      - "8096:8096"
    volumes:
      - ./config:/config
      - ./cache:/cache
      - ./media:/media
```

### Plex

```yaml
version: '3'
services:
  plex:
    image: plexinc/pms-docker
    container_name: plex
    restart: always
    ports:
      - "32400:32400"
    environment:
      - PLEX_CLAIM=your-claim-token
    volumes:
      - ./config:/config
      - ./media:/data
```

---

## Developer Tools

### Gitea — self-hosted Git

```yaml
version: '3'
services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    restart: always
    ports:
      - "3000:3000"
      - "22:22"
    volumes:
      - ./data:/data
```

### Code Server — VS Code in browser

```yaml
version: '3'
services:
  code-server:
    image: codercom/code-server:latest
    container_name: code-server
    restart: always
    ports:
      - "8080:8080"
    environment:
      - PASSWORD=your-password
    volumes:
      - ./config:/home/coder/.config
      - ./projects:/home/coder/project
```

---

## Monitoring & Alerting

### Uptime Kuma

```yaml
version: '3'
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    restart: always
    ports:
      - "3001:3001"
    volumes:
      - ./data:/app/data
```

### Grafana + Prometheus

```yaml
version: '3'
services:
  prometheus:
    image: prom/prometheus
    restart: always
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - grafana:/var/lib/grafana

volumes:
  grafana:
```

---

## Recommended Resources

| Name | Description | Link |
|------|-------------|------|
| **VPSVIP** | VPS reviews & recommendations | [Site](https://vpsvip.net) |
| Docker Hub | Image registry | [Site](https://hub.docker.com) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://vpsvip.net">VPSVIP</a> |
  <a href="https://clashvip.net">ClashVIP</a>
</p>
