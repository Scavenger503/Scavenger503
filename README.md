# Hey, I'm Scavenger 👋

Infrastructure engineer, self-hosting enthusiast, and perpetual homelab builder. I design and operate production-grade infrastructure, build security automation pipelines, and write my own tools in Go when the off-the-shelf ones don't fit — then document everything I break and fix along the way.

> **Moving everything in-house.** Over the past few months I've been replacing third-party apps in my lab (Homepage, BookStack, Netdata, Watchtower, and more) with my own self-hosted Go apps. Most of them are private because they handle work and personal data, but they're listed below so you can see what I've been building.

---

## 🖥️ What I Run

A multi-node homelab running 80+ self-hosted services across dedicated physical machines, Synology and UGREEN NAS units, a Proxmox AI node, and a self-hosted Active Directory domain, all managed as one environment.

| Machine | Role |
|---|---|
| Lenovo M710q | Primary Docker host: in-house Go apps, N8N, Linkwarden, LinkStack |
| Lenovo M715q (DevOps) | Security & DevOps: Wazuh SIEM, Argus monitoring server, ntfy |
| Lenovo M715q (K3s) | Dedicated K3s cluster node: Kubernetes workloads, Falco |
| HP ProDesk 600 G4 Mini | `dc01`: Samba AD domain controller (Debian 13) + Gatekeeper |
| Synology DS923+ | NAS: backups, storage, vDSM |
| vDSM (on DS923+) | Monitoring & AI stack: Uptime Kuma, Ntopng, VoidWatch Bot, Hermes Agent |
| UGREEN DXP2800 | NAS: media & hardware transcoding (Jellyfin) |
| ThinkStation P510 (Proxmox) | Virtualization + local AI (Luna on Ollama, 100 GB RAM) |
| Dell OptiPlex | Proxmox Backup Server |
| Raspberry Pi | DNS & DHCP: AdGuard Home (dual instance) |
| Fedora 43 KDE | Daily driver |

All external access goes through Cloudflare Tunnels. No inbound ports are open.

---

## 🚀 Featured Public Projects

| Project | Description | Status |
|---|---|---|
| **HomeLab** | Production infrastructure across Docker, Kubernetes, and Proxmox | ✅ Active |
| **K3s Cluster** | GitOps-managed Kubernetes cluster with Prometheus/Grafana monitoring | ✅ Live |
| **Wazuh AI Security Pipeline** | Automated SIEM alerting: Wazuh → N8N → Luna AI → Telegram | ✅ Live |
| **NTOPNG-Alerts** | Network threat detection: Ntopng → N8N → Luna AI → Telegram | ✅ Live |
| **🛡️ Guardian** | A lightweight Docker container update watcher written in Go, built to replace the now-archived Watchtower. It monitors labeled containers, compares SHA digests, and automatically pulls and restarts updated images, with Telegram notifications at every step | ✅ Live |

**Guardian highlights:**
- Published on Docker Hub and GHCR
- CI/CD via GitHub Actions
- Non-root container, label opt-in, digest-based comparison

`Go` `Docker` `GitHub Actions` `Self-hosted` `Open Source`

---

## 🔒 In-House Tools (Private)

These are self-hosted apps I designed and built for my day-to-day work and my lab. They run on my own hardware, mostly LAN-only, and the source isn't public. They share the same base: written in **Go**, deployed with **Docker Compose**, and built with admin login, **2FA + recovery codes**, **SMTP** alerts and password resets, and automated backups.

| Tool | What it does | Replaces | Status |
|---|---|---|---|
| **✒️ Redline** | Canned-response and knowledge-base tool for support work. Keeps rich text formatting, inline images, and copy-ready tables, with separate workspaces and PDF export | UpNote / Trilium | ✅ Deployed |
| **⏰ Deadline** | Jira-style task tracker built as Redline's companion, mainly for ticket follow-ups. Dashboard, filterable list, Kanban board, calendar view, and email reminders | To-do apps | ✅ Deployed |
| **🎛️ ScavDeck** | Homelab start page with a web-based editor (no more editing YAML over SSH), automatic favicon fetching, and live device status. Electric red cyberpunk theme | Homepage | ✅ Deployed |
| **👁️ Argus** | Fleet monitoring server with lightweight Go agents on every node (Linux, Synology DSM, UGREEN). Tracks CPU, RAM, fans, disks, and network traffic, with SMTP and Telegram alerts and self-updating agents | Netdata / Prometheus + Grafana | ✅ Running |
| **🔍 LogVista** | Debug log analyzer. Extracts log archives and detects OS, hardware, RAID, service, and error patterns to find the root cause. AI analysis runs fully local so customer data never leaves the network | — | ✅ Deployed |
| **📚 Baseline** | Personal wiki for technical write-ups and lab documentation, built on the Redline codebase | BookStack | ✅ Deployed |
| **🚪 Gatekeeper** | Read-only dashboard for my Samba AD domain. Shows joined devices online/offline, domain sign-ins, audit logs, and alerts, and handles DC backups. Runs as a systemd service on the domain controller | — | ✅ Deployed |
| **🗄️ RBP Vault** | Encrypted file-sharing portal for client work. Per-client folders, upload request links, and Telegram notifications when uploads arrive | Google Drive / Dropbox | ✅ Live |

**On the roadmap:**
- 🌿 **In-house Git server**: my own GitHub for all projects, syncing to GitHub only when needed
- 📡 **Uptime monitor**: Go replacement for Uptime Kuma, joining Argus and Gatekeeper
- 🧪 **Runtime security sensor**: a Falco-style detection engine written from scratch in Go

---

## ☸️ K3s Kubernetes Cluster

A production K3s cluster running on dedicated hardware, fully managed via GitOps with ArgoCD. All workloads are defined as Kubernetes manifests stored in GitHub, and changes auto-sync to the cluster.

**Live public access:**
- 🏠 [k3s-homepage.scavenger.pro](https://k3s-homepage.scavenger.pro): Cluster dashboard
- 📊 [k3s-grafana.scavenger.pro](https://k3s-grafana.scavenger.pro): Prometheus/Grafana monitoring (anonymous viewer)
- 🔀 ArgoCD: GitOps pipeline (documented on GitHub)

**Stack:**
```
GitHub (source of truth)
    │
    ▼
ArgoCD (GitOps controller)
    ├── Homepage
    ├── Prometheus + Grafana
    ├── Falco + Falcosidekick
    └── Traefik ingress

Cloudflare Tunnel → Traefik → Kubernetes pods
```

**Documentation:** K3s Setup Guides

---

## 🤖 Luna AI: Security Intelligence Layer

Luna is my AI security analyst. She takes raw alerts from Wazuh (SIEM), Ntopng (network traffic), and Falco (Kubernetes runtime security), triages them in real time, and sends plain-English SOC-style reports to Telegram with a threat assessment, context, and recommended actions.

Luna runs in two places: as a **Claude-powered agent** (N8N workflows plus a self-hosted Hermes Agent) and as a **fully local model** on Ollama on my Proxmox node, for anything that shouldn't leave the network.

**Pipeline:**
```
Wazuh SIEM ──────┐
Ntopng Alerts ───┼──▶ N8N / Hermes webhooks ──▶ Luna (Claude API) ──▶ Telegram
Falco (K3s) ─────┘
```

**What Luna does:**
- Receives security alerts from three independent monitoring sources
- Enriches each alert with AI-powered triage analysis
- Delivers structured SOC-style reports including severity, confidence, and recommended actions
- Runs 24/7 on her own, catching real production events overnight
- Escalates critical alerts via push notification, bypassing Do Not Disturb for urgent threats

---

## 🛡️ Security Stack

- **Wazuh SIEM**: log aggregation, threat detection, file integrity monitoring across all nodes
- **Falco**: Kubernetes runtime security, routed to Telegram via Falcosidekick
- **Ntopng**: real-time network flow analysis with active threat intelligence feeds (Abuse.ch, Emerging Threats, IPsum)
- **Samba AD**: self-hosted Active Directory domain (no Windows Server license) with NAS and Linux clients joined, audited by Gatekeeper
- **VoidWatch Bot**: Telegram bot for Ntopng network alerts
- **Luna AI**: Claude-powered and local-model alert triage and SOC analysis
- **AdGuard Home**: DNS-level filtering across the entire network (dual instance for redundancy)
- **Cloudflare WAF**: edge protection for all public-facing services
- **Uptime Kuma**: service availability monitoring with instant alerting

---

## 🎯 Currently Working On

- 🌿 Building an in-house Git server in Go
- 🪟 Hybrid Windows/Linux Active Directory: joining Windows 11 clients and rolling out Group Policy
- 👁️ Argus: Windows and macOS agents
- 📜 Terraform Associate (004) certification
- ☁️ AWS Cloud Practitioner certification
- 🔒 CompTIA Security+

## 📜 Certifications

**Earned**
- Associate's Degree in Cybersecurity (NOVA)
- Google IT Support Professional Certificate
- Google Workspace Administrator Professional Certificate

**In progress**
- HashiCorp Terraform Associate
- Certified Kubernetes Administrator (CKA)
- AWS Cloud Practitioner
- CompTIA Security+
- GitHub Actions

---

## 🌐 Links

- 🌍 World of Hackers: [worldofhackers.io](https://worldofhackers.io)
- 🎵 Zyntherix Music: [zyntherixmusic.com](https://zyntherixmusic.com)
- 🎙️ DarkHours FM: [darkhoursfm.com](https://darkhoursfm.com)
- 🔗 Scavvy Link Shortener: [go.scavenger.pro](https://go.scavenger.pro)
- 💬 The Quote Codex: [wisdom.scavenger.pro](https://wisdom.scavenger.pro)
- 📖 Scavenger Stories: [stories.scavenger.pro](https://stories.scavenger.pro)
- 👤 About Me: [about.scavenger.pro](https://about.scavenger.pro)

---

## 🧰 Tech Stack

`Go` `Docker` `Docker Compose` `Kubernetes (K3s)` `Portainer` `ArgoCD` `Helm` `Prometheus` `Grafana` `Falco` `Cloudflare` `Wazuh` `N8N` `Ntopng` `AdGuard Home` `Samba AD` `Google Workspace` `Synology DSM` `UGOS` `Proxmox` `Ollama` `Fedora Linux` `Debian` `Bash` `YAML` `Git` `Terraform` `Traefik`
