# Homelab
Infrastructure-as-code for Docker services on Unraid: Docker Compose stacks deployed by Komodo, routed by Traefik.

## Layout
- `compose/infra.yaml` - Komodo v2 (core + periphery, FerretDB/Postgres backend). The only stack run by Unraid's Compose Manager.
- `stacks/` - service stacks, declared in `komodo/resources.toml` and deployed by Komodo's Resource Sync:
  - `proxy.yaml` - Traefik reverse proxy
  - `core.yaml` - core infrastructure (Postgres, pgAdmin, dyndns, Cloudflare Tunnel, Pocket ID login, Tailscale)
  - `home.yaml` - Home Assistant
  - `media.yaml` - Plex, *arr stack (incl. Lidarr), Seerr, sabnzbd, Pinchflat; gluetun + slskd (dormant, see Music)
  - `music.yaml` - Music Assistant on the IoT VLAN (Spotify -> Onkyo, KEF LSX II, Satellite1 speakers); Navidrome; musicflow (dormant, see Music)
  - `ai.yaml` - local AI backends on the RTX GPU (Ollama, Whisper, Chatterbox, Kokoro)
  - `chat.yaml` - Open WebUI (uses Ollama + Chatterbox/Kokoro)
  - `ash.yaml` - personal SvelteKit site (private ghcr.io image, internal only)
  - `typing.yaml` - kids typing game (`apps/typing`, static page, internal only)
  - `photos.yaml` - Immich photo library (originals on the `family` ZFS mirror, ML on the GPU)
  - `winnow-site.yaml` - Winnow's website, public via the Cloudflare tunnel (ghcr.io image built by jamesfpate/winnow)
  - `github-runner.yaml` - benchwarmer: self-hosted GitHub Actions runners (label `homelab`) for the private repos' Linux
    jobs, a warm pool per repo plus more while jobs queue (config `appdata/benchwarmer/benchwarmer.yaml`; `GH_RUNNER_TOKEN`
    in the .env). Private repos only.
  - `fusion.yaml` - Part Bench, parametric CAD in the browser (private ghcr.io image pinned to a commit, internal only)
- `apps/` - small first-party services built by Komodo from this repo (`musicflow`, `typing`). "Deploy on push" only
  redeploys a stack whose compose file changed, so an app-only change also needs a bump of the stack's `x-app-version`.
- `scripts/` - `create-networks.sh` (one-time VLAN setup), `update-komodo.sh` (daily Komodo update),
  `container-watchdog.sh` (every 5 min: start containers stuck in "created", restart an unhealthy Traefik)
- `appdata/` - config files to copy into `/mnt/user/appdata/`
- `.local/` - private working notes (gitignored)

Validate a stack: `docker compose -f stacks/<stack>.yaml config`

## Conventions
- Networks: macvlan per VLAN, created once by `scripts/create-networks.sh` and `external` in every stack:
  - 192.168.1.x - Private/management (br0)
  - 192.168.20.x - Public services (br0.20)
  - 192.168.40.x - IoT (br0.40)
  - 192.168.60.x - Downloads/media (br0.60)
  - 192.168.70.x - Cameras (br0.70; UniFi Protect only, no Docker network)
- Container IPs are static (see Services below).
- HTTP services are routed via Traefik labels as `<service>.<domain>`; Traefik handles TLS (wildcard cert, Cloudflare DNS-01; needs `CF_API_EMAIL` and `CF_DNS_API_TOKEN`) and the LAN IP allowlist.
- Internal apps have no login of their own where possible (Radarr/Sonarr/Lidarr/Prowlarr/Bazarr: auth method External); the
  `ipallowlist` middleware (main VLAN 192.168.1.0/24 + VPN 192.168.3.0/24) is the access control. Logins stay on Komodo,
  Navidrome (per-user data), Plex and Seerr.
- Secrets/env live only in `/mnt/user/appdata/env/.env` on the server, never in the repo. Compose files assume Unraid paths; app data lives in `/mnt/user/appdata/<service>/`.
- Pin versions via image tags; databases stay on a fixed major. Traefik is pinned too and excluded from the 03:00 auto-update
  (a recreated Traefik that fails to start takes every LAN app down; upgrade it deliberately and check it came back).
- Unraid's `/etc` is RAM-backed, so Komodo's keys, backups and periphery root live under `/mnt/user/appdata/komodo/`.
- GPUs: Intel iGPU for Plex transcoding; NVIDIA RTX PRO 4000 Blackwell (24 GB, Unraid Nvidia Driver plugin, open kernel module) for the ai stack via `runtime: nvidia`.
- Camera person detection is done by UniFi Protect on the UDM SE and surfaced in Home Assistant via the UniFi Protect integration.

## Server Setup

### Unraid file/folder setup
- Create folders in appdata for each service. add any appdata files from repo to the appdata folder.
- add /mnt/user/appdata/env/.env folder via ssh and set env variables

### Unraid app setup
- run `scripts/create-networks.sh` once on the host to create the VLAN networks.
- `mkdir -p /mnt/user/appdata/komodo/ferretdb-state && chown 1000:1000 /mnt/user/appdata/komodo/ferretdb-state` (FerretDB runs as uid 1000).
- install community app compose manager and add `compose/infra.yaml` as a stack named `komodo`, using `/mnt/user/appdata/env/.env`, and start it.
- in Komodo, create a Resource Sync named `homelab` pointing at this repo with resource path `komodo/resources.toml`, then run it to create the stacks in `stacks/`.
- in Komodo, add a Pushover alerter for failed deploys / updates.

### Updates
- pushing compose changes to `main` deploys them within ~5 minutes (Komodo "Deploy on push" procedure).
- container images auto-update daily at 03:00 (Komodo "Global Auto Update"). Pin a version in the image tag to hold it back.
- Komodo itself (`compose/infra.yaml`) is updated daily at 04:00 by `scripts/update-komodo.sh`, run from the Unraid User Scripts plugin (installs infra.yaml from main after validating it, then pulls new images).
- `scripts/container-watchdog.sh` runs every 5 minutes from User Scripts (`*/5 * * * *`): Docker's restart policy ignores a
  container that was recreated but never started, which is how a Traefik auto-update caused a 40 h outage.

### Monitoring
- Gatus (`apps/gatus/config.yaml`, built into the image by `stacks/core.yaml`; bump `x-app-version` there after editing) checks
  every Traefik name, MQTT, postgres, the voice services and a few devices each minute and sends Pushover alerts after 3
  failures. A 404 counts as down (Traefik's answer for a missing/dropped route). UI at status.domain.com.
- Komodo alerter (Pushover, set up in the UI): failed procedures/deploys, server unreachable, CPU/memory/disk.
- Healthchecks.io dead-man's switch: `container-watchdog.sh` pings `HC_PING_URL` (from the .env) every 5 minutes; Healthchecks
  alerts when the pings stop (the server, Docker or the internet down), which nothing on the server can report.
- Unraid notifications (Settings -> Notifications, Pushover agent): array, disk SMART, parity.

## UniFi network notes
- VLANs 20/40/60/70 have "Isolate Network" on (auto "Isolated Networks" block policies, priority 30000).
- Custom firewall policy "Main to IoT": allow 192.168.1.0/24 -> 192.168.40.0/24, auto-allow return traffic
  (lets phones/computers control and cast to IoT devices; IoT still can't initiate into main).
- Gateway mDNS Proxy: Custom, main + IoT, all services (Spotify Connect / Cast / AirPlay discovery across VLANs).
- IGMP snooping off on main and IoT (multicast discovery reliability).
- Internal names are per-host UDM local DNS records (A -> 192.168.1.2, Traefik); no wildcard. New Traefik service = add a record.
- Public DNS also has `*.jamespate.dev -> 192.168.1.2` (Cloudflare, DNS-only), so the internal names resolve on devices whose DNS
  bypasses the UDM (the work laptop via Zscaler); the address is only reachable on the LAN/VPN. Explicit records (`wg`, `request`, `winnow`) win.
- Domain: `jamespate.dev` since 2026-11 (was `jamespate.net`). Cloudflare redirect rules on the jamespate.net zone send
  `<name>.jamespate.net` to `<name>.jamespate.dev` (same path) and the apex/www to `jamespate.dev`, for everyone (the
  `*`, apex and `www` records are proxied placeholders, 192.0.2.1). Traefik also holds a `*.jamespate.net` cert and
  redirects (`OLD_DOMAIN` in .env) for LAN devices still using UDM `.net` records; drop it once those are gone.
  Mail (Fastmail) is separate DNS.
- Keep 192.168.1.50-53 and other container IPs outside the UDM DHCP range (Docker assigns them, UDM doesn't know).
- If casting to the Onkyo wakes the TV: LG SIMPLINK Auto Power Sync off (keeps ARC/volume control).

## Hosts & devices
192.168.1.1 - UniFi Dream Machine SE (gateway, UniFi Protect cameras, WireGuard VPN server for remote access)  
192.168.1.41 - KVM (remote console for the Unraid server)  
192.168.1.42 - Unraid server (homelab, homelab.local / homelab.home)  

## Services
192.168.1.2 - Traefik - traefik.domain.com  
192.168.1.4 - Dyndns - dyndns.domain.com  
192.168.1.7 - Gatus uptime checks - status.domain.com  
192.168.1.8 - ESPHome build container (only while scripts/flash-satellite1.sh runs)  
192.168.1.10 / 192.168.60.10 - Plex - plex.domain.com  
192.168.1.11 - pgadmin - db.domain.com  
192.168.1.13 - postgres  
192.168.1.14 / 192.168.40.46 / 192.168.60.14 - Navidrome - listen.domain.com  
192.168.1.20 - Immich - photos.domain.com  
192.168.1.21 - Pocket ID (passkey OIDC login) - id.domain.com  
192.168.1.22 - Tailscale subnet router (remote access to 192.168.1.0/24; phones). The host itself
(192.168.1.42/32) is routed by the Unraid Tailscale plugin (node `unraid`), since macvlan containers can't reach it.  
192.168.1.25 - ash (personal site, internal only) - ash.domain.com  
192.168.1.26 - typing (kids typing game, internal only) - type.domain.com  
192.168.1.27 - musicflow dashboard (inbox by source, keep rates) - inbox.domain.com  
192.168.1.29 - fusion (Part Bench parametric CAD, internal only) - fusion.domain.com  
192.168.1.40 / 192.168.40.40 - Home Assistant - ha.domain.com  
192.168.1.31 / 192.168.40.31 - Mosquitto MQTT (HA <-> AWTRIX clock; MQTT_USER/MQTT_PASS in .env)  
192.168.1.32 - mta-trains (Q at Beverley Rd -> MQTT)  
192.168.1.33 - mta-trains-f (F at Church Av -> MQTT)  
192.168.1.55 - wakeword-trainer - wakeword.domain.com (microWakeWord trainer UI; stop when idle)  
192.168.1.109 - Satellite1 voice satellite (custom firmware, see below)  
192.168.40.45 - Music Assistant (IoT VLAN, with its speakers) - music.domain.com  
192.168.1.50 - Whisper speech-to-text (Wyoming :10300, GPU)  
192.168.1.51 - Chatterbox Turbo text-to-speech (Wyoming :10300, GPU)  
192.168.1.52 - Ollama local LLM (:11434, GPU)  
192.168.1.53 - Kokoro text-to-speech (Wyoming :10300, CPU)  
192.168.1.54 - chat.domain.com  
192.168.1.42:9120 - Komodo - komodo.domain.com  
192.168.60.3 - Cloudflare Tunnel (public: request.domain.com -> Seerr, winnow.domain.com -> Winnow site)  
192.168.60.61 - Prowlarr - indexer.domain.com  
192.168.60.62 - Sonarr - tv.domain.com  
192.168.60.63 - Radarr - movies.domain.com  
192.168.60.64 - Bazarr - subtitles.domain.com  
192.168.60.65 - Seerr (was Overseerr) - request.domain.com  
192.168.60.66 - sabnzbd - usenet.domain.com  
192.168.60.67 - Pinchflat (YouTube -> kids-youtube) - youtube.domain.com  
192.168.60.68 - Lidarr - albums.domain.com  
192.168.60.69 - gluetun + slskd (phase 2) - soulseek.domain.com  
192.168.60.71 - musicflow (phase 2, no UI)  
192.168.60.72 - Winnow website (public via tunnel) - winnow.domain.com  

## Music
Self-hosted replacement for Spotify discovery, with offline listening on Android. Status: **phase 1** (library + playback).
Phase 2 services are in the compose files with `profiles: ["discovery"]`, so Komodo doesn't start them.

### How it works
- Files: `/mnt/user/plexmedia/music/` -> `library/` (permanent), `inbox/<source>/` (auditioning), `playlists/` (`.nsp` smart playlists).
- Navidrome serves everything. Users: `james` (Symfonium on Android, Feishin on Mac; linked to ListenBrainz) and
  `house` (Music Assistant; no ListenBrainz). Stars, ratings and plays are per user, so household listening never
  reaches recommendations or the inbox. Spotify stays shared and is never connected to ListenBrainz.
- Lidarr (nightly + Tubifarry plugin) fills `library/` with albums via Prowlarr + sabnzbd (Usenet).
- Phase 2 inbox: always `INBOX_SIZE` (50) unheard songs, about 3 hours: a day of commuting plus extra.
  - Daily 19:30 `musicflow ingest` counts unheard inbox tracks and adds only enough to get back to 50, taking
    one at a time from ListenBrainz Weekly Exploration, ListenBrainz Fresh Releases, Last.fm similar artists (seeded
    from a random 8 of your starred artists each night) and each subreddit in `SUBREDDITS`
    (all-time top 100, then month, then week: `REDDIT_WINDOWS`)
    (`inbox/<source>/`). It never goes past 50 and never re-offers anything it has tried before.
  - Symfonium keeps the `Inbox` and `Starred` smart playlists downloaded.
  - Daily 19:00 `musicflow promote`: starred -> ListenBrainz love, beets-tagged into `library/`, re-starred;
    rated 1 -> ListenBrainz hate, deleted; heard (a logged play) and not starred -> deleted at the next promote
    (`PLAYED_GRACE_HOURS=0`; a logged play needs about half the track, so quick skips stay unheard). Only an
    explicit 1-star rating is reported to ListenBrainz as a dislike (`HEARD_FEEDBACK=none`). Unheard tracks are never
    removed, so Symfonium's "min. play percentage before marking as played" is set low (~10%) so that a quick skip
    counts as a play. (`INBOX_TTL_DAYS` can expire unstarred tracks by age instead; off by default.) It only ever
    deletes under `inbox/`.
  - Skipping early doesn't log a play, so a skipped track stays in the inbox; rate it 1 to clear it.
- slskd runs behind gluetun on its own AirVPN WireGuard device with a forwarded port (Soulseek needs inbound).
  The UDM `downloads-to-airvpn` policy route stays paused: it can't pass an inbound port and would also
  send Seerr's Cloudflare Tunnel through Switzerland.
- Why these tools (Sept 2026): Navidrome + Symfonium is the only pairing with auto-updating offline playlists and
  separate star/rating fields; Jellyfin has no track ratings, Plexamp downloads don't drop deleted tracks.
  Explo (and SoulSync, DroppedNeedle) were considered, but none do the star-to-keep loop or respect a fixed inbox
  size (Explo drops its whole weekly batch regardless), hence `apps/musicflow`, which also pulls Weekly Exploration.

### Phase 1 setup
1. `mkdir -p /mnt/user/plexmedia/music/{library,inbox,playlists} /mnt/user/downloads/slskd /mnt/user/appdata/{navidrome,lidarr}`,
   `chown -R 1003:100` them; copy `appdata/music/playlists/Starred.nsp` into `/mnt/user/plexmedia/music/playlists/`.
2. Add `NAVIDROME_USER` / `NAVIDROME_PASSWORD` to the server `.env`. Push; Komodo deploys Navidrome and Lidarr.
3. UDM local DNS: `listen` and `albums` -> 192.168.1.2.
4. Navidrome (listen.<domain>): create `james` first (admin; owns the smart playlists), then `house`.
   Accounts: MusicBrainz + ListenBrainz; in Navidrome as `james`, Personal > ListenBrainz > link.
5. Lidarr (albums.<domain>): root folder `/music/library`; download client sabnzbd (category `music`,
   `/downloads/usenet`); add Lidarr as an app in Prowlarr. System > Plugins: install Tubifarry, then set its
   metadata source to the community mirror (Lidarr's own metadata server is unreliable in 2026).
6. Seed: add artists in Lidarr. For a track list, skim an Exportify CSV of Spotify likes first (shared account).
7. Apps: Symfonium -> `https://listen.<domain>` as `james`, offline rule for playlist `Starred` (Wi-Fi only);
   Feishin on the Mac; Music Assistant -> Subsonic provider `http://192.168.40.46:4533` as `house`.
   Away from home: UDM WireGuard. Stars only in Symfonium/Feishin/Navidrome web (Music Assistant is the `house` user).

### Phase 2: turn on discovery (after a few weeks of listening as `james`)
1. AirVPN Client Area: Config Generator -> new device `slskd`, WireGuard; Ports -> add a port, assign to `slskd`.
   Soulseek account: register by logging in once with any client. Fill the phase 2 vars in the server `.env`.
2. `mkdir -p /mnt/user/appdata/{gluetun,slskd,musicflow}`, `chown` as above.
3. Copy `appdata/music/playlists/Inbox.nsp` into the music `playlists/` folder; Symfonium offline rule for `Inbox`.
4. Delete the `profiles: ["discovery"]` lines in `stacks/media.yaml` and `stacks/music.yaml`; push.
   DNS: `soulseek` -> 192.168.1.2.
5. Lidarr: Tubifarry Soulseek download client -> `http://192.168.60.69:5030` + `SLSKD_API_KEY`, path `/downloads/slskd`.
6. `musicflow` starts with `DRY_RUN=true`: check `docker logs musicflow` after the first 19:00 run, or run
   `docker exec musicflow python -m musicflow promote` by hand; then set `DRY_RUN=false` in `stacks/music.yaml`.
   Other commands: `ingest all|exploration|fresh|r/<subreddit>`, `sync-loves`, `seed /config/liked.csv --limit 500`.
   Local LLM (Ollama, `OLLAMA_URL`): parses Reddit titles and scores every candidate 0–10 for taste. `LLM_FILTER=false`
   is shadow mode (scores logged + on the dashboard, nothing skipped); flip to true once the score predicts keeps.
   Album stars: star an album in Navidrome/Symfonium/Feishin and `musicflow wants` (every 30 min) adds it to Lidarr
   and starts a search; the dashboard lists them under "Wanted albums".
   Provenance: each inbox file gets a comment tag `musicflow: <source> <date>`, Navidrome gets an `Inbox - <source>`
   smart playlist per source, and every add/keep/dislike/drop is logged to `/config/musicflow.db`, which feeds the
   dashboard at inbox.<domain> (`musicflow-web`; copy `appdata/musicflow/nginx.conf` to `/mnt/user/appdata/musicflow/`).
7. Pin/upgrade deliberately: Lidarr nightly, slskd, gluetun and Navidrome are pinned so the 03:00
   auto-update can't change them. yt-dlp inside musicflow self-updates daily (YouTube breaks it often).
8. `musicflow` is built from `apps/musicflow` (`pull_policy: build`). A plain redeploy reuses the old image, so after
   changing its code rebuild it (Komodo stack build/redeploy with build, or `docker compose build musicflow`).

## Home Assistant extras
- `appdata/homeassistant/packages/animal_sounds.yaml` + `animal_sounds/fetch.py`: "what sound does a cow make?" via the
  voice agent (Ollama, Assist API). The agent calls `script.animal_sound(animal, room)` as a tool; the script plays
  `/config/www/animals/<animal>.mp3` on the room's Music Assistant speaker, waits for it, then the agent answers in
  words. Missing clips are fetched once from Freesound (`FREESOUND_API_KEY` in the server `.env`, passed in by
  `home.yaml`) and cached. Expose the script to Assist once (Settings > Voice assistants > Expose). Config uses
  `homeassistant: packages:` for YAML feature bundles; copy `packages/` and `animal_sounds/` to `/mnt/user/appdata/homeassistant/`.
- HACS is installed (community integrations, e.g. KEF Connector for the LSX II).
- MQTT: Mosquitto in the `home` stack (192.168.1.31 for HA, 192.168.40.31 for IoT devices). HA's MQTT integration points at
  192.168.1.31 with `MQTT_USER`/`MQTT_PASS`; AWTRIX points at 192.168.40.31 with HA discovery on. Config file in `appdata/mosquitto/`.
- Satellite1 (192.168.1.109) runs our own build, `appdata/esphome/satellite1-4f31a0.yaml`: FutureProofHomes' dashboard
  config pinned to a release tag, plus the custom "hey clanker" wake word (`appdata/esphome/wakewords/`, trained with the
  wakeword-trainer; keep only the standard manifest fields, ESPHome rejects the trainer's extras). Build and flash with
  `scripts/flash-satellite1.sh` on the host after copying `appdata/esphome/` to `/mnt/user/appdata/esphome/`. Don't use
  FutureProofHomes' own OTA (it drops hey clanker); `packages/satellite1_firmware.yaml` notifies the phone on a new
  release, then bump `ref` and set ESPHOME_VERSION in the script to their `requirements.txt` version at that tag.
- Clock (Ulanzi TC002, official AWTRIX NG 1.2.2, prefix `clock`, http://officeclock.home / 192.168.40.60): `packages/clock.yaml`
  pushes one always-on layout app, `main`, every minute: time, weather icon and temperature fixed on top; Q (7:45-9:00), F
  (8:15-9:00), rain later today and now playing scroll along the bottom (date when idle). Built-in Time is the fallback
  when HA stops pushing. Knob/buttons control the LG TV while it is on.
  Train times come from `apps/mta` containers (`mta-trains`, `mta-trains-f`: MTA GTFS-RT -> MQTT `transit/...`, no API key).
  After changing apps/mta bump `x-app-version`. Weather icons live in `appdata/homeassistant/clock_icons/`.
  After a reflash (USB installer from Blueforcer/awtrix-ng releases; needs the stock Ulanzi app on the clock) redo:
  Wi-Fi, MQTT 192.168.40.31 + creds + prefix `clock` + HA discovery, `PUT /api/v1/system` `{"tz":"EST5EDT,M3.2.0,M11.1.0",
  "tzName":"America/New_York"}`, `PATCH /api/v1/settings` `{"time24h":false,"timeShowAmPm":true,"timeLeadingZero":false,
  "useCelsius":false}`, upload the icons (`POST /api/v1/files?dir=/ICONS`), and `clock/cmd/apps/order`
  `{"order":["main","Time"],"disabled":["Status"]}`. HA entities are `*.clock_*`.
