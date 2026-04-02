# VPS Docker 模板合集

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/CG-spring/vps-docker-templates.svg?style=flat-square)](https://github.com/CG-spring/vps-docker-templates/stargazers)

> VPS Docker 模板合集 - 开箱即用的 docker-compose 配置模板
> 
> 一键部署各种自建服务：网盘、博客、密码管理器、媒体服务器等

**中文** | **[English](README_EN.md)**

---

## 目录

- [快速开始](#快速开始)
- [网盘服务](#网盘服务)
- [博客/CMS](#博客cms)
- [密码管理](#密码管理)
- [媒体服务器](#媒体服务器)
- [开发工具](#开发工具)
- [监控告警](#监控告警)

---

## 快速开始

### 安装 Docker

```bash
curl -fsSL https://get.docker.com | bash
systemctl enable docker && systemctl start docker
```

### 使用模板

```bash
# 克隆仓库
git clone https://github.com/CG-spring/vps-docker-templates.git
cd vps-docker-templates

# 选择服务启动
cd nextcloud && docker-compose up -d
```

---

## 网盘服务

### Nextcloud 私有网盘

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

### Alist 网盘列表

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

### MinIO 对象存储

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

## 博客/CMS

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

### Ghost 博客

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

### Typecho 博客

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

## 密码管理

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

---

## 媒体服务器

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

## 开发工具

### Gitea 自建 Git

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

### Code Server (VS Code)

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

## 监控告警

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

## 推荐资源

| 名称 | 说明 | 链接 |
|------|------|------|
| **VPSVIP** | VPS 主机测评与推荐 | [官网](https://vpsvip.net) |
| Docker Hub | 镜像仓库 | [官网](https://hub.docker.com) |

---

## License

MIT License - 2026

<p align="center">
  <a href="https://vpsvip.net">VPSVIP</a> |
  <a href="https://clashvip.net">ClashVIP</a>
</p>