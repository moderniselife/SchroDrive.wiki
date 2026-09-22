# Architecture

## Layout

```
src/
├── core/           # config, db (bun:sqlite WAL), utils, blacklist, logger, mediaClassifier, rateLimitStore, tokenRotator
├── providers/      # 14 files — interface + registry + 11 providers
├── services/       # arrBridge, webdavBridge, organizer, mount, deadScanner, overseerr, cloudLinks/ …
├── indexers/       # prowlarr, jackett + stremio scrapers
├── integrations/   # plex, jellyfin, emby, trakt, mdblist, listrr
├── server.ts       # Express API + SSE
└── index.ts        # CLI (commander)
```

## Data Flow

```
Overseerr ──webhook/poll──┐
Radarr/Sonarr ─qBit API──┤
Plex/Jellyfin/Emby ─watchlist─┤
Trakt/Mdblist/Listrr ─────────┤
                             ▼
                      SchröDrive
                             ├─search→ Prowlarr/Jackett
                             ├─search→ Torrentio/Comet/Zilean/Mediafusion
                             └─add→ TorBox / RealDebrid / AllDebrid / … (11) → WebDAV Bridge → rclone Mount → /mnt/schrodrive
                                                                                          └→ Organizer → /mnt/schrodrive/organized → Plex/Jellyfin
```

## Mount Layout (rclone combine)

```
/mnt/schrodrive/
├── realdebrid/__all__/  anime/  shows/  movies/
├── torbox/__all__/  anime/  shows/  movies/
├── cloud/mega|dropbox|gdrive|onedrive/
├── cloud-links/mega|gdrive|http/
└── webdav/<external>/
```

`webdavBridge` translates API keys into WebDAV so rclone needs no native creds. Organizer classifies via `mediaClassifier` (CRC → shows → movies).

## DeadTorrent Lifecycle

```
download failure → retry (rotates download_tokens on 429/503) → stale cache → failure count
  <10 → serve stale
  >=10 → dead → Phase A same-provider repair → Phase B cross-provider → delete+blacklist+re-search
```

SQLite (`bun:sqlite` WAL) persists `processed_watchlist`, `dead_torrents`, `rate_limit_state`, `blacklist_backup`, `processed_overseerr`, `known_magnets`, `strm_codes` — but the app degrades gracefully if DB is deleted.

## *arr Bridge

Fake qBittorrent Web API v2 on `ARR_BRIDGE_PORT` (8282) when `ARR_BRIDGE_ENABLED=true`. Radarr/Sonarr add as qBittorrent (`localhost:8282`, no auth). Bridge: `POST /api/v2/torrents/add` → `registry.addMagnetWithStrategy` → poll `listTorrents` every 15s → scan mount every 10s → symlink to `/mnt/schrodrive/downloads/<category>/` → `GET /api/v2/torrents/info` reports `pausedUP` for import.

See `src/services/arrBridge.ts:115` for hash handling (hex + base32 via `base32ToHex` in `core/utils.ts:94`).
