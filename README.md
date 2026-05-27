# Homelab — Self-Hosted Media & Automation Infrastructure

A production-grade self-hosted media server and network automation stack built on enterprise hardware. This project covers bare-metal server provisioning, hypervisor configuration, containerized service orchestration, VPN networking, and secure remote access — all designed, troubleshot, and maintained independently.

---

## Project Highlights

- Provisioned **Proxmox VE** from bare metal on an enterprise HP ProLiant server
- Designed and deployed a **multi-container Docker stack** with 12+ services
- Implemented **network isolation** using custom Docker bridge networks and static IP assignments
- Routed all download traffic through a **VPN kill switch** (Gluetun) to prevent IP leaks
- Established **zero-trust remote access** via Cloudflare Tunnel — no open inbound ports required
- Managed **cross-stack networking** between independent Docker Compose projects using external networks
- Configured automated media management pipeline from request to download to library organization

---

## Hardware

| Component | Details |
|---|---|
| **Server** | HP ProLiant DL380p Gen8 |
| **CPU** | Dual Intel Xeon E5-2697 v2 (24 cores / 48 threads) |
| **RAM** | 60GB DDR3 ECC |
| **Storage** | 8x 600GB HPE SAS HDDs (4.8TB raw) |
| **Network** | HP Ethernet 10Gb 2-port 530FLR-SFP+ |

---

## Software Stack

### Hypervisor — Proxmox VE

- Installed Proxmox VE on bare metal, replacing default HP firmware environment
- Configured storage pools from 8x SAS drives
- Created and managed Ubuntu Server VM for Docker workloads
- Resolved XFS filesystem resize issues after volume group expansion (`xfs_growfs`)
- Diagnosed and fixed VM lock file issues (`qm unlock`) and APT repository conflicts

### Containerization — Docker & Docker Compose

- Split services across **two independent Compose stacks** (`jellyfin/` and `servarr/`) for separation of concerns
- Configured a **custom bridge network** (`servarrnetwork`, subnet `<YOUR_SUBNET>/24`) with static IP assignments per container
- Linked stacks together by declaring `jellyfin_default` as an **external network** in the servarr compose, allowing Cloudflare tunnel to reach both
- Used `.env` files for secrets and environment variable management

---

## Service Architecture

```
                        ┌─────────────────────────────────┐
                        │        Proxmox VE Host           │
                        │                                  │
                        │  ┌──────────────────────────┐   │
                        │  │      Docker VM           │   │
                        │  │                          │   │
                        │  │  ┌────────────────────┐  │   │
Internet ──────────────────>│  │  Cloudflare Tunnel │  │   │
  (No open ports)       │  │  └────────┬───────────┘  │   │
                        │  │           │               │   │
                        │  │     ┌─────┴──────┐        │   │
                        │  │     │            │        │   │
                        │  │  Jellyfin    Jellyseerr   │   │
                        │  │     │            │        │   │
                        │  │  ┌──┴────────────┴──┐    │   │
                        │  │  │   *arr Stack      │    │   │
                        │  │  │ Sonarr/Radarr/    │    │   │
                        │  │  │ Lidarr/Bazarr/    │    │   │
                        │  │  │ Prowlarr          │    │   │
                        │  │  └──────────┬────────┘    │   │
                        │  │             │              │   │
                        │  │  ┌──────────┴────────┐    │   │
                        │  │  │  Gluetun VPN       │    │   │
                        │  │  │  Kill Switch       │    │   │
                        │  │  │  qBittorrent       │    │   │
                        │  │  │  NZBGet            │    │   │
                        │  │  └───────────────────-┘    │   │
                        │  └──────────────────────────┘   │
                        └─────────────────────────────────┘
```

---

## VPN & Network Security

A key design goal was ensuring **no download traffic ever leaves unencrypted or outside the VPN tunnel.**

- **Gluetun** acts as a network gateway container — qBittorrent and NZBGet run with `network_mode: service:gluetun`, meaning they share Gluetun's network stack entirely
- If the VPN drops, **all download traffic stops** — there is no fallback to the clearnet
- **Deunhealth** monitors container health and automatically restarts unhealthy containers that depend on the VPN
- Prowlarr and Flaresolverr also route through the VPN to protect indexer traffic
- VPN connectivity verified using `docker exec gluetun wget -qO- https://ipinfo.io`

---

## Remote Access — Cloudflare Tunnel

Configured **Cloudflare Tunnel (cloudflared)** for secure remote access without exposing any ports on the home router.

**How it works:**

- `cloudflared` container establishes an outbound-only encrypted connection to Cloudflare's edge
- Cloudflare routes `jellyfin.<your-domain>.com` to the tunnel, then internally to `jellyfin:8096`
- Zero inbound firewall rules required — the attack surface is eliminated entirely

**Challenge solved:** The Cloudflare tunnel container needed to reach services across two separate Docker Compose stacks (`servarrnetwork` and `jellyfin_default`). Solved by declaring `jellyfin_default` as an external network in the servarr compose and attaching cloudflared to both networks simultaneously.

| Service | Public URL |
|---|---|
| Jellyfin | https://jellyfin.\<your-domain\>.com |
| Jellyseerr | https://seerr.\<your-domain\>.com |

---

## Media Automation Pipeline

End-to-end automated pipeline from content request to organized library:

```
User Request (Jellyseerr)
        │
        ▼
  Sonarr / Radarr        ← decides quality, grabs release
        │
        ▼
   Prowlarr               ← searches indexers (via VPN)
        │
        ▼
qBittorrent / NZBGet     ← downloads (via VPN kill switch)
        │
        ▼
  Sonarr / Radarr        ← renames, moves to /data/tv or /data/movies
        │
        ▼
     Jellyfin             ← serves to any device, anywhere
```

- **Bazarr** runs alongside Sonarr/Radarr to automatically fetch subtitles
- All services share a unified `/data` volume with a consistent folder structure, following the [TRaSH Guides](https://trash-guides.info) hardlink setup to avoid duplicate storage usage

---

## Directory Structure

```
/docker/
├── servarr/          # arr stack + VPN + cloudflared
│   ├── compose.yaml
│   ├── .env
│   ├── sonarr/
│   ├── radarr/
│   ├── lidarr/
│   ├── bazarr/
│   ├── prowlarr/
│   ├── qbittorrent/
│   ├── nzbget/
│   ├── gluetun/
│   └── seerr/
└── jellyfin/
    └── compose.yaml

/data/
├── torrents/
│   ├── movies/
│   ├── tv/
│   └── music/
├── usenet/
│   ├── movies/
│   ├── tv/
│   └── music/
├── movies/
├── tv/
└── music/
```

---

## Technical Skills Demonstrated

- **Linux administration** — Ubuntu Server, systemd, filesystem management, permissions
- **Virtualization** — Proxmox VE, VM provisioning, resource allocation
- **Containerization** — Docker, Docker Compose, multi-stack networking
- **Networking** — bridge networks, VPN tunneling, DNS, firewall concepts
- **Security** — VPN kill switch, zero-trust access, no exposed inbound ports
- **Troubleshooting** — Diagnosed VPN config errors, container dependency failures, network isolation issues, filesystem resize problems

---

## References

- [TechHutTV Homelab Guide](https://github.com/TechHutTV/homelab)
- [Proxmox VE Documentation](https://pve.proxmox.com/wiki/Main_Page)
- [Gluetun Wiki](https://github.com/qdm12/gluetun/wiki)
- [Cloudflare Tunnel Docs](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [TRaSH Guides](https://trash-guides.info)
- [Servarr Wiki](https://wiki.servarr.com)
