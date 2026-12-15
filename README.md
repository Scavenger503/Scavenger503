# Hey, I'm Scavenger 👋

Infrastructure engineer, self-hosting enthusiast, and perpetual homelab builder. I design and run a multi-node lab the way I'd run production: GitOps, monitoring, alerting, backups, and no open inbound ports. I build security automation pipelines, write my own tools in Go when off-the-shelf ones don't fit, and document everything I break and fix along the way.

> **Moving everything in-house.** Over the past few months I've replaced third-party apps in my lab (Homepage, BookStack, Netdata, Watchtower, Calendly, form builders, and more) with self-hosted Go apps of my own. Most are private because they handle work and personal data, but they're listed below so you can see what I've been building.

---

## 🖥️ What I Run

A multi-node homelab running 80+ self-hosted services across dedicated machines, Synology and UGREEN NAS units, a Proxmox AI node, and a self-hosted Active Directory domain, all managed as one environment.

| Machine | Role |
|---|---|
| Lenovo M710q | Primary Docker host: in-house Go apps, n8n, LinkStack |
| Lenovo M715q (DevOps) | Security & DevOps: Wazuh SIEM, Argus monitoring server, ntfy |
| Lenovo M715q (K3s) | Dedicated K3s node: Kubernetes workloads, Falco |
| HP ProDesk 600 G4 Mini | Samba AD domain controller (Debian 13) + Gatekeeper |
| Synology DS923+ | NAS: backups, storage, vDSM |
| vDSM (on DS923+) | Monitoring & AI stack: Uptime Kuma, Ntopng, VoidWatch Bot, Hermes Agent |
| UGREEN DXP2800 | NAS: media, hardware transcoding (Jellyfin), Hotline alert hub, Vigil, Mainline |
| ThinkStation P510 (Proxmox) | Virtualization + local AI (Luna on Ollama, 100 GB RAM) |
| Dell OptiPlex | Proxmox Backup Server |
| Raspberry Pi | DNS & DHCP: AdGuard Home (dual instance) |
| Fedora 43 KDE | Daily driver |

All external access goes through Cloudflare Tunnels. Admin interfaces stay on the LAN, and no inbound ports are open.

---

## 🚀 Featured Public Projects

| Project | Description | Status |
|---|---|---|
| **HomeLab** | Infrastructure docs and manifests across Docker, Kubernetes, and Proxmox | ✅ Active |
| **K3s Cluster** | GitOps-managed Kubernetes cluster with Prometheus/Grafana monitoring | ✅ Live |
| **Wazuh AI Security Pipeline** | Automated SIEM alerting: Wazuh → n8n → Luna AI → Telegram | ✅ Live |
| **NTOPNG-Alerts** | Network threat detection: Ntopng → n8n → Luna AI → Telegram | ✅ Live |
| **🛡️ Guardian** | Lightweight Docker container update watcher in Go, built to replace the archived Watchtower. Monitors labeled containers, compares image digests, and pulls and restarts updated images, with Telegram notifications at every step | ✅ Live |

**Guardian highlights:**
- Published on Docker Hub and GHCR
- CI/CD via GitHub Actions
- Non-root container, label opt-in, digest-based comparison
- Helm deployment for Kubernetes

`Go` `Docker` `GitHub Actions` `Helm` `Self-hosted` `Open Source`

---

## 🔒 In-House Tools (Private)

Self-hosted apps I designed and built for my day-to-day work and my lab. They run on my own hardware, mostly LAN-only, and the source isn't public. They share the same base: written in **Go** (standard library first), deployed with **Docker Compose**, with admin login, **2FA + recovery codes**, **SMTP** alerts and password resets, encrypted secrets, and automated backups.

| Tool | What it does | Replaces | Status |
|---|---|---|---|
| **✒️ Redline** | Canned-response and knowledge-base tool for support work. Keeps rich text, inline images, and copy-ready tables, with separate workspaces and PDF export | UpNote / Trilium | ✅ Deployed |
| **⏰ Deadline** | Jira-style task tracker built as Redline's companion, mainly for ticket follow-ups. Dashboard, filterable list, Kanban board, calendar view, and email reminders | To-do apps | ✅ Deployed |
| **🎛️ ScavDeck** | Homelab start page with a web-based editor (no more editing YAML over SSH), automatic favicon fetching, and live device status | Homepage | ✅ Deployed |
| **👁️ Argus** | Fleet monitoring server with lightweight Go agents (Linux, Windows, Synology DSM, UGREEN). Tracks CPU, RAM, fans, disks, and network traffic, with SMTP and Telegram alerts and self-updating agents | Netdata / Prometheus + Grafana | ✅ Running |
| **📣 Hotline** | Central alert hub: every lab app sends alerts to one API, and Hotline delivers them through a single Telegram bot with per-app tokens | Per-app bots | ✅ Running |
| **💾 Backline** | Backup dashboard that watches nightly backups from every node to the NAS and alerts on missed or failed runs | Manual checks | ✅ Deployed |
| **🔍 LogVista** | Debug log analyzer. Extracts log archives and detects OS, hardware, RAID, service, and error patterns to find the root cause. AI analysis runs fully local so customer data never leaves the network | — | ✅ Deployed |
| **📚 Baseline** | Personal wiki for technical write-ups and lab documentation, built on the Redline codebase | BookStack | ✅ Deployed |
| **🚪 Gatekeeper** | Read-only dashboard for my Samba AD domain. Shows joined devices online/offline, domain sign-ins, audit logs, and alerts, and handles DC backups. Runs as a systemd service on the domain controller | — | ✅ Deployed |
| **🗄️ RBP Vault** | Encrypted file-sharing portal for client work. Per-client folders, upload request links, and Telegram notifications when uploads arrive | Google Drive / Dropbox | ✅ Live |
| **📥 Pipeline** | Multi-brand forms inbox (requests, submissions, inquiries) with themed public forms per brand, file uploads, and layered spam protection: honeypot, signed form timers, rate limits, and Cloudflare Turnstile | Tally / hosted form builders | ✅ Live |
| **📅 Dateline** | Booking app for consultations: event types, weekly availability, busy-time sync from external calendars (ICS), calendar invites, video-call rooms, reminders, and guest reschedule/cancel links | Calendly | 🛠️ Rolling out |
| **📡 Vigil** | Uptime monitor running on separate hardware from the services it watches. HTTP, ping/TCP, DNS, and SSL-expiry checks with Telegram and email alerts | Uptime Kuma | ✅ Running |
| **🌿 Mainline** | Self-hosted Git server, my own GitHub: repositories over HTTPS with personal access tokens, import from GitHub, and syncing back to GitHub only when a project goes public | GitHub / Forgejo | ✅ Deployed |
| **🎫 Frontline** | Helpdesk/ticket system: queue and detail views, reply locking so two agents don't answer the same ticket, rich-text replies, and large log uploads | Hosted helpdesks | 🧪 Testing |

**On the roadmap:**
- 🧪 **Runtime security sensor**: a Falco-style detection engine written from scratch in Go

---

## ☸️ K3s Kubernetes Cluster

A K3s cluster on dedicated hardware, fully managed via GitOps with ArgoCD. All workloads are defined as Kubernetes manifests stored in GitHub, and changes auto-sync to the cluster.

**Live public access:**
- 🏠 [k3s-homepage.scavenger.pro](https://k3s-homepage.scavenger.pro): Cluster dashboard
- 📊 [k3s-grafana.scavenger.pro](https://k3s-grafana.scavenger.pro): Prometheus/Grafana monitoring (read-only viewer)
- 🔀 ArgoCD: GitOps pipeline (documented on GitHub)

**Stack:**
```
GitHub (source of truth)
    │
    ▼
ArgoCD (GitOps controller)
    ├── Homepage
    ├── kube-prometheus-stack (Helm)
    ├── Falco + Falcosidekick (Helm, modern eBPF)
    └── Traefik ingress

Cloudflare Tunnel → Traefik → Kubernetes pods
```

**Documentation:** K3s Setup Guides

---

## 🤖 Luna AI: Security Intelligence Layer

Luna is my AI security analyst. She takes raw alerts from Wazuh (SIEM), Ntopng (network traffic), and Falco (Kubernetes runtime security), triages them in real time, and sends plain-English SOC-style reports to Telegram with a threat assessment, context, and recommended actions.

Luna runs in two places: as a **Claude-powered agent** (n8n workflows plus a self-hosted Hermes Agent) and as a **fully local model** on Ollama on my Proxmox node, for anything that shouldn't leave the network.

**Pipeline:**
```
Wazuh SIEM ──────┐
Ntopng Alerts ───┼──▶ n8n / Hermes webhooks ──▶ Luna (Claude API or local Ollama) ──▶ Telegram
Falco (K3s) ─────┘
```

**What Luna does:**
- Receives security alerts from three independent monitoring sources
- Filters known noise and merges alert bursts before triage
- Delivers structured SOC-style reports with severity, confidence, and recommended actions
- Runs 24/7 on her own, catching real events overnight
- Escalates critical alerts via push notification, bypassing Do Not Disturb for urgent threats

---

## 🛡️ Security Stack

- **Wazuh SIEM**: log aggregation, threat detection, file integrity monitoring across all nodes
- **Falco**: Kubernetes runtime security, routed to Telegram via Falcosidekick
- **Ntopng**: real-time network flow analysis with threat intelligence feeds (Abuse.ch, Emerging Threats, IPsum)
- **Samba AD**: self-hosted Active Directory domain (no Windows Server license) with NAS and Linux clients joined, audited by Gatekeeper
- **VoidWatch Bot**: Telegram bot for Ntopng network alerts
- **Luna AI**: Claude-powered and local-model alert triage and SOC analysis
- **AdGuard Home**: DNS-level filtering across the network (dual instance for redundancy)
- **Cloudflare WAF + Tunnels**: edge protection for every public service, zero open inbound ports
- **Uptime Kuma**: service availability monitoring with instant alerting

---

## 🎯 Currently Working On

- 🎫 Frontline: customer portal, auto-close rules, and ticket history
- 🪟 Hybrid Windows/Linux Active Directory: joining Windows 11 clients and rolling out Group Policy
- 👁️ Argus: macOS agent
- 📜 Certifications (below)

## 📜 Certifications

**Earned**
- Associate of Applied Science, Cybersecurity (NOVA)
- Google IT Support Professional Certificate
- Google Workspace Administrator Professional Certificate
- Linux Command Line Certificate (Coursera)

**In progress**
- CompTIA Security+
- HashiCorp Terraform Associate (004)
- AWS Cloud Practitioner

---

## 🌐 Links

- 🛡️ RBP Security: [rbpsecurity.co](https://rbpsecurity.co)
- 🌍 World of Hackers: [worldofhackers.io](https://worldofhackers.io)
- 🎵 Zyntherix Music: [zyntherixmusic.com](https://zyntherixmusic.com)
- 🎙️ DarkHours FM: [darkhoursfm.com](https://darkhoursfm.com)
- 🔗 Scavvy Link Shortener: [short.scavenger.pro](https://short.scavenger.pro)
- 💬 The Quote Codex: [codex.scavenger.pro](https://codex.scavenger.pro)
- 📖 Scavenger Stories: [stories.scavenger.pro](https://stories.scavenger.pro)
- 👤 About Me: [scavenger.pro](https://scavenger.pro)

---

## 🧰 Tech Stack

`Go` `Docker` `Docker Compose` `Kubernetes (K3s)` `Helm` `ArgoCD` `Traefik` `Portainer` `Prometheus` `Grafana` `Falco` `Wazuh` `Ntopng` `n8n` `Cloudflare (Tunnels, WAF, Zero Trust, Turnstile)` `Samba AD` `AdGuard Home` `Proxmox` `Ollama` `Synology DSM` `UGOS` `Google Workspace` `Fedora` `Debian` `Bash` `YAML` `Git` `GitHub Actions`
