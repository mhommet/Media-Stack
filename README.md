# Media Stack - Automated Media Server

Complete Docker-based media automation stack with VPN protection, featuring Jellyfin, Radarr, Sonarr, qBittorrent, and more.

## 📦 Stack Components

- **VPN**: Gluetun (WireGuard) - Protects torrent traffic
- **Torrent Client**: qBittorrent - Downloads media via VPN
- **Indexer Manager**: Prowlarr - Manages torrent trackers
- **Movie Manager**: Radarr - Automated movie downloads
- **TV Manager**: Sonarr - Automated TV show downloads
- **Subtitle Manager**: Bazarr - Automated subtitle downloads
- **Media Server**: Jellyfin - Streams your media library
- **Request Manager**: Jellyseerr - User-friendly request interface
- **Discord Bot**: Requestrr - Request media via Discord
- **Library Scanner**: Autoscan - Instant library updates
- **Cloudflare Bypass**: FlareSolverr - Access protected indexers

## 🚀 Quick Start

### Prerequisites

1. Docker and Docker Compose installed
2. External networks created:
```
docker network create media_net
docker network create proxy_net
```

3. NordVPN account (or any WireGuard VPN)

### Installation

1. **Clone the repository**
```
git clone https://github.com/yourusername/media-stack.git
cd media-stack
```

2. **Generate WireGuard credentials**

Install wg-nord tool (requires Rust):
```
cargo install wg-nord
```

Get NordVPN access token: https://my.nordaccount.com/dashboard/nordvpn/

Generate WireGuard config:
```
wg-nord --server nl1000.nordvpn.com --token YOUR_NORDVPN_TOKEN
```

3. **Configure environment**
```
cp .env.example .env
nano .env
```

Fill in your WireGuard credentials from step 2.

4. **Adjust paths**

Edit `.env` to match your media storage location:
```
MEDIA_ROOT=/your/media/path
MOVIES_PATH=/your/media/path/Films
TV_SHOWS_PATH=/your/media/path/Series
```

5. **Start the stack**
```
docker compose up -d
```

6. **Verify VPN connection**
```
docker exec qbittorrent-vpn wget -qO- ifconfig.me
```

Should show VPN IP (not your real IP).

## 🌐 Access URLs

| Service | URL | Default Port |
|---------|-----|--------------|
| qBittorrent | http://localhost:8080 | 8080 |
| Prowlarr | http://localhost:9696 | 9696 |
| Radarr | http://localhost:7878 | 7878 |
| Sonarr | http://localhost:8989 | 8989 |
| Bazarr | http://localhost:6767 | 6767 |
| Jellyfin | http://localhost:8096 | 8096 |
| Jellyseerr | http://localhost:5055 | 5055 |
| Requestrr | http://localhost:4545 | 4545 |
| Autoscan | http://localhost:3030 | 3030 |

## ⚙️ Configuration Guide

### 1. Prowlarr Setup
- Add indexers (torrent sites)
- Configure FlareSolverr (http://flaresolverr:8191) for Cloudflare-protected sites
- Add Radarr and Sonarr as apps

### 2. Radarr/Sonarr Setup
- Add qBittorrent as download client: `http://qbittorrent-vpn:8080`
- Connect to Prowlarr for indexers
- Set up root folders: `/movies` and `/tv`
- Configure Autoscan webhook for instant library updates

### 3. Jellyfin Setup
- Add movie library: `/media/movies`
- Add TV library: `/media/shows`
- Configure users and permissions

### 4. Jellyseerr Setup
- Connect to Jellyfin
- Link Radarr and Sonarr for requests

## 🔒 Security Notes

- **Never commit `.env` file** (contains VPN credentials)
- Change default passwords on first login
- Use reverse proxy (Nginx Proxy Manager, Traefik) for HTTPS
- Regenerate WireGuard credentials periodically

## 📝 Updating WireGuard Config

To change VPN server location:

1. Generate new config:
```
wg-nord --server lu100.nordvpn.com --token YOUR_TOKEN
```

2. Resolve server IP:
```
nslookup lu100.nordvpn.com
```

3. Update `.env` with new credentials

4. Restart VPN container:
```
docker compose restart qbittorrent-vpn qbittorrent
```

## 🛠️ Troubleshooting

**VPN not connecting:**
```
docker logs qbittorrent-vpn
```

**qBittorrent not downloading:**
- Check VPN is connected: `docker exec qbittorrent-vpn wget -qO- ifconfig.me`
- Verify network binding in qBittorrent settings

**Radarr/Sonarr can't reach qBittorrent:**
- Use `http://qbittorrent-vpn:8080` (not localhost)

## 📚 Documentation

- [Gluetun VPN](https://github.com/qdm12/gluetun)
- [qBittorrent](https://github.com/qbittorrent/qBittorrent)
- [Prowlarr](https://wiki.servarr.com/prowlarr)
- [Radarr](https://wiki.servarr.com/radarr)
- [Sonarr](https://wiki.servarr.com/sonarr)
- [Jellyfin](https://jellyfin.org/docs/)