# Docker Setup

## Why Docker?

Docker packages applications into isolated containers.

Benefits:

- Easy deployment
- Portability
- Isolation
- Easy updates
- Simplified backups

---

# Docker Concepts Used

- Images
- Containers
- Volumes
- Networks
- Environment Variables

---

# Nextcloud Master Container

From the repository root, create the Docker bridge used by the tunnel connector. Run the network command once.

```powershell
docker network create nextcloud-tunnel
docker compose -f docker/compose.yml config
docker compose -f docker/compose.yml up -d
```

Compose starts the AIO master container. Open `https://localhost:8080` to complete setup after configuring the [Cloudflare Tunnel](05-Cloudflare-Tunnel.md). Review the [environment settings](../docker/environment.md) before the first start. For an existing installation, use its current data path and AIO configuration volume.

---

# Verify Running Containers

```powershell
docker ps
```

---

# View Logs

```powershell
docker logs nextcloud-aio-mastercontainer
```

---

# Restart Container

```powershell
docker restart nextcloud-aio-mastercontainer
```

---

# Stop Container

```powershell
docker stop nextcloud-aio-mastercontainer
```

---

# Remove Container

```powershell
docker rm nextcloud-aio-mastercontainer
```

---

# Docker Volumes

Persistent storage is handled using Docker volumes.

View volumes:

```powershell
docker volume ls
```

---

# Docker Networking

```mermaid
flowchart LR

DockerDesktop --> DockerNetwork

DockerNetwork --> Apache

DockerNetwork --> PostgreSQL

DockerNetwork --> Redis

DockerNetwork --> Nextcloud
```

---

# Environment Variables Used

| Variable | Purpose |
|----------|---------|
| APACHE_PORT | Reverse proxy port |
| APACHE_IP_BINDING | Apache binding |
| NEXTCLOUD_DATADIR | Data directory |
| APACHE_ADDITIONAL_NETWORK | Shared bridge for Apache and cloudflared |
| SKIP_DOMAIN_VALIDATION | Initial setup behind Cloudflare Tunnel |

---

# Best Practices

- Never delete volumes unless intentionally resetting the installation.
- Restart containers after changing configuration.
- Monitor logs before troubleshooting.
- Keep Docker Desktop updated.

---

# References

- Docker Documentation
- Nextcloud AIO Documentation
