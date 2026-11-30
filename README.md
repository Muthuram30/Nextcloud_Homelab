# ☁️ Nextcloud Homelab — Self-Hosted Private Cloud with Docker & Cloudflare Tunnel

![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue?logo=windows)
![Docker](https://img.shields.io/badge/Docker-Desktop-2496ED?logo=docker)
![Nextcloud](https://img.shields.io/badge/Nextcloud-AIO-0082C9?logo=nextcloud)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-F38020?logo=cloudflare)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Project-Completed-success)
![Maintained](https://img.shields.io/badge/Maintained-Yes-brightgreen)

> A fully documented, end-to-end engineering journey: turning a home PC into a secure, internet-accessible private cloud — without port forwarding, without a static IP, and without trusting a third-party storage provider with personal data.

---

## 📖 Overview

This repository documents the complete design, deployment, and operation of a **self-hosted Nextcloud instance**, running on **Docker Desktop (Windows 11)**, exposed securely to the internet through a **Cloudflare Tunnel**, and managed entirely through **Nextcloud All-in-One (AIO)**.

It was built to solve a real, personal problem — needing reliable, private, cross-device file storage — while working around a real, common infrastructure obstacle: an ISP-assigned **CGNAT (Carrier-Grade NAT)** connection that makes traditional port forwarding impossible.

This is not a copy-paste tutorial. Every document in this repository explains:

- **What** was done
- **Why** it was done that way
- **What alternatives existed**, and why they were rejected
- **What broke**, and how it was fixed
- **What would be done differently** next time

The result is both a working homelab and a written record of the decision-making behind it — intended to demonstrate real DevOps, systems administration, and networking competency to recruiters, collaborators, and future-me.

---

## 🎯 Project Goals

| Goal | Outcome |
|---|---|
| Build a private, self-hosted alternative to Google Drive / iCloud | ✅ Achieved with Nextcloud AIO |
| Avoid recurring cloud storage subscription costs | ✅ One-time hardware, no monthly storage fees |
| Expose the service securely over HTTPS | ✅ Cloudflare Tunnel + managed TLS |
| Solve remote access without port forwarding (CGNAT) | ✅ Outbound-only tunnel, no exposed ports |
| Learn production-grade container orchestration | ✅ Docker Compose, volumes, networking |
| Support multiple users with isolated storage & sharing | ✅ Nextcloud user/group management |
| Document the entire process to a portfolio standard | ✅ This repository |

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    subgraph Internet
        U[User / Any Device]
    end

    subgraph Cloudflare["Cloudflare Edge Network"]
        CF[Cloudflare Tunnel + DNS + TLS]
    end

    subgraph Home["Home Network (Behind CGNAT)"]
        direction TB
        CFD[cloudflared connector]
        subgraph Docker["Docker Desktop - Windows 11 Host"]
            AIO[Nextcloud AIO Master Container]
            APACHE[Nextcloud Apache Container :11000]
            DB[(PostgreSQL)]
            REDIS[(Redis Cache)]
            COLLAB[Collabora / Office]
        end
        DATA[(Persistent Storage Volume<br/>D:/CloudServer/Data)]
        EXT[(External Storage Mount<br/>N:/NextcloudExternal)]
    end

    U -- HTTPS --> CF
    CF -- Encrypted Outbound Tunnel<br/>No Inbound Ports --> CFD
    CFD --> APACHE
    APACHE --> AIO
    AIO --> DB
    AIO --> REDIS
    AIO --> COLLAB
    APACHE --> DATA
    APACHE --> EXT
```

> 📌 **Key architectural decision:** the tunnel connection is initiated **outbound** from inside the home network to Cloudflare. No inbound port is ever opened on the router, which is what makes this design work even under CGNAT. See the [Cloudflare Tunnel guide](docs/05-Cloudflare-Tunnel.md) for the full reasoning.

---

## 🧰 Technology Stack

| Technology | Role | Why This Choice |
|---|---|---|
| **Windows 11** | Host operating system | Existing hardware already available; no need for a dedicated Linux box |
| **Docker Desktop** | Container runtime | Isolates services, reproducible deployments, easy rollback |
| **Nextcloud AIO** | Cloud application suite | Official, supported, bundles DB/cache/office/antivirus with sane defaults |
| **Cloudflare Tunnel** | Secure remote access | Solves CGNAT without VPN, without exposing ports, free tier available |
| **Cloudflare DNS** | Domain resolution | Free, integrates natively with Tunnel, supports proxied records |
| **Docker Volumes / Bind Mounts** | Persistent storage | Survives container recreation; data lives independently of the container lifecycle |
| **PowerShell** | Host administration | Runs Docker and Compose commands on Windows |
| **Git & GitHub** | Documentation & version control | Portfolio visibility, change history, collaboration |

---

## 📂 Repository Structure

- [docker/compose.yml](docker/compose.yml) defines the AIO master container.
- [docs/](docs/) covers Docker Desktop, the tunnel, storage, users and recovery.
- [docs/Images/](docs/Images/) and [docs/Videos/](docs/Videos/) contain the project diagrams and walkthrough.

---

## 🚀 Quick Start

Clone this repository on Windows 11 with Docker Desktop in Linux container mode. Follow the [Docker setup](docs/04-Docker-Setup.md) to start the master container, the [tunnel guide](docs/05-Cloudflare-Tunnel.md) to connect Apache to Cloudflare, and the [AIO configuration guide](docs/07-Nextcloud-Configuration.md) to finish installation.

---

## ✨ Features Delivered

- 🔒 Secure HTTPS access via Cloudflare-managed TLS certificates
- 🌍 Remote access from any device, anywhere — no VPN client required
- 🚫 Zero open inbound ports on the home router
- 👥 Multi-user support with per-user quotas and group-based sharing
- 🔗 Public and password-protected share links with expiry dates
- 💾 Persistent storage decoupled from container lifecycle
- 📦 External storage mounts for archival data
- 🔁 Backup, restore and updates through the Nextcloud AIO interface
- 🩺 Documented troubleshooting for every major failure encountered

---

## 📚 Documentation Index

| # | Document |
| --- | --- |
| 01 | [Project overview](docs/01-Project-Overview.md) |
| 02 | [System requirements](docs/02-System-Requirements.md) |
| 03 | [Installation](docs/03-Installation.md) |
| 04 | [Docker setup](docs/04-Docker-Setup.md) |
| 05 | [Cloudflare Tunnel](docs/05-Cloudflare-Tunnel.md) |
| 06 | [DNS configuration](docs/06-DNS-Configuration.md) |
| 07 | [Nextcloud configuration](docs/07-Nextcloud-Configuration.md) |
| 08 | [Storage](docs/08-Storage.md) |
| 09 | [User management](docs/09-User-Management.md) |
| 10 | [Security](docs/10-Security.md) |
| 11 | [Backup and restore](docs/11-Backup-and-Restore.md) |
| 12 | [Troubleshooting](docs/12-Troubleshooting.md) |
| 13 | [Lessons learned](docs/13-Lessons-Learned.md) |
| 14 | [Future roadmap](docs/14-Future-Roadmap.md) |

---

## 🖼️ Diagrams and Demo

- [Architecture and setup diagrams](docs/Images/)
- [Project walkthrough](docs/Videos/proj.mp4)

---

## 🗺️ Future Roadmap

| Planned Addition | Purpose |
|---|---|
| Prometheus + Grafana | Monitoring & alerting for container health and resource usage |
| Vaultwarden | Self-hosted password manager alongside Nextcloud |
| WireGuard | Secondary private VPN access path as a redundancy to the tunnel |
| Automated offsite backups | 3-2-1 backup strategy with encrypted offsite copy |
| Migration to a dedicated Linux host | Remove dependency on Windows/Docker Desktop overhead |

---

## 🤝 Contributing

This is primarily a personal documentation project, but corrections, clarifications, and suggestions are welcome via Issues or Pull Requests.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 👤 Author

**Muthuraman**
• Docker • Cloud Infrastructure • Networking • Self-Hosting

If this repository helped you, consider ⭐ starring it.
