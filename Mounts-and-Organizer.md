# Mounts and Organizer

## WebDAV Bridge

Built-in translation layer (`src/services/webdavBridge.ts`) that turns API keys into WebDAV endpoints for rclone. No native WebDAV creds needed for most providers (MegaDebrid has none). Each provider gets a port `9115-9127` (see `config.ts`). Bridge does: directory cache (`WEBDAV_CACHE_TTL_S=30`), download URL cache (`WEBDAV_DOWNLOAD_CACHE_TTL_S=14400` — 4h, CDN URLs live hours), stale-while-locked, `503 Retry-After` for rclone.

## rclone Mount

`src/services/mount.ts` does:

* Force-unmount stale FUSE (`Transport endpoint is not connected`, `EEXIST`) on startup — unlike `pd_zurg` which locks the host
* Per-provider `rclone.conf` with `combine` backend
* Health monitor: watches rclone logs for IO errors, `readdir` checks, auto-remount after 5 failures
* Options via `MOUNT_OPTIONS` (full override) or compose from `MOUNT_VFS_CACHE_MODE`, `MOUNT_DIR_CACHE_TIME`, `MOUNT_POLL_INTERVAL`, etc.

## Cloud & External Mounts

* `CLOUD_MOUNTS_ENABLED` — MEGA (`megajs`), Dropbox, GDrive (service account), OneDrive via `rclone` `combine` under `cloud/`
* `CLOUD_LINKS_ENABLED` — public shared folders via `cloudLinks/bridge.ts:911...` adapters (`megaAdapter`, `gdriveAdapter` with `escapeDriveQueryValue`, `httpAdapter`, `dropboxAdapter`)
* `WEBDAV_MOUNTS_ENABLED` — third-party WebDAV via `webdav.json`

## Organizer

`src/services/organizer.ts` + `mediaParser.ts` + `organizerReview.ts`:

* Walks `__all__` (Zurg style) or provider roots, groups by `mediaClassifier`
* `parseMediaFilename` gives `matched|ambiguous|unmatched` with `confidence`; `organizerReview` defers `ambiguous` to `/api/organizer/review` for manual accept/dismiss + audit log
* Creates `ORGANIZED_BASE` (`<MOUNT_BASE>/organized`) with TMDB/TVMaze lookups, `symlink`|`copy`|`move` modes
* Prunes broken symlinks each pass, respects `getWebdavSkipList()`
