# 🛡️ Secure AI Homelab on Raspberry Pi 5

**Zero-trust, AI-automated, fully monitored self-hosted infrastructure** – built as a real-world IT Support / SysAdmin portfolio project.

![Architecture](diagrams/architecture.mmd.png)
Live Uptime: [Uptime Kuma](https://your-uptime-link) | Dashboard: [Portainer](https://portainer.yourdomain)

## ✨ Key Features
- Zero-trust access: **Tailscale** + **Cloudflare Tunnel** (no open ports)
- Full IaC: **Ansible** playbooks for everything
- Container orchestration: Docker + Portainer
- AI operations: **OpenClaw** agent with auto-remediation
- Workflow automation: **n8n**
- 24/7 monitoring + alerts: Uptime Kuma + Grafana + Telegram bot
- Automated updates & backups: Watchtower + Restic

## 🛠 Tech Stack
- **Hardware**: Raspberry Pi 5 8GB + PCIe SSD + active cooler
- **OS**: Raspberry Pi OS Bookworm (64-bit)
- **Core**: Ansible, Docker Compose, Tailscale, cloudflared
- **Monitoring**: Uptime Kuma, Prometheus + Grafana, Netdata
- **Automation**: n8n, OpenClaw, Watchtower
- **Security**: Fail2Ban, UFW, Ansible Vault

## 📊 Architecture
```mermaid
flowchart TD
    Internet --> Tailscale & Cloudflare
    Tailscale & Cloudflare --> Pi5[Docker on Pi 5]
    Pi5 --> n8n & OpenClaw & Services
    Monitoring --> Telegram & Grafana
