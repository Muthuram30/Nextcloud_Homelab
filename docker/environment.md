# Compose configuration

| Option | Purpose |
| --- | --- |
| `APACHE_PORT` | Apache listens on port `11000` for the tunnel connector. |
| `APACHE_IP_BINDING` | The Apache port published to Windows is bound to loopback. |
| `APACHE_ADDITIONAL_NETWORK` | Attaches AIO's Apache container to the existing `nextcloud-tunnel` bridge. |
| `SKIP_DOMAIN_VALIDATION` | Enables initial setup behind Cloudflare Tunnel. Configure DNS and the tunnel route separately. |
| `NEXTCLOUD_DATADIR` | Host path for primary Nextcloud data. Set it before first setup and keep the configured path when restarting an existing deployment. |

For an internal Windows drive, use Docker Desktop path syntax such as `/run/desktop/mnt/host/d/CloudServer/Data`. AIO uses the Docker socket mounted at `/var/run/docker.sock` to manage its containers.
