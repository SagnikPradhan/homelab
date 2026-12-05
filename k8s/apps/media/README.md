# Media

Git only holds the manifests. Each app keeps its settings on its own volume, backed up by VolSync, so a restore brings
them back. On a fresh install, set each app up once in its web UI, in the order below. Logins are in Bitwarden
(`Home <App>`). Apps reach each other at `<app>.media.svc.cluster.local`.

## Decypharr

Hands torrents to TorBox and downloads the results.

- Create the login.
- Add TorBox with its API key.
- Download mode, folder `/data/downloads/decypharr`.
- Categories: `sonarr`, `radarr`, `mylar`, `manga`.
- Add `cbz`, `cbr`, `pdf`, `epub` to the allowed file types.
- Turn Hearsay off.
- Note the API token; the other apps use it as the qBittorrent password.

## Sonarr and Radarr

- Create the login.
- Root folder: `/data/tv` (Sonarr), `/data/movies` (Radarr).
- Download client: qBittorrent, host `decypharr`, port `8282`, user `decypharr`, password the Decypharr API token,
  category `sonarr` / `radarr`. Turn on "remove completed".
- Media management: use hardlinks.
- Connect: Jellyfin (Emby/Jellyfin notification), host `jellyfin`, port `8096`, so new files show up right away.

## Prowlarr

- Create the login.
- Indexers: Nyaa, Knaben, The Pirate Bay.
- Apps: Sonarr, Radarr and Mylar with their API keys, full sync.
- Download client: Decypharr like above, category `manga` (manga is grabbed from Prowlarr directly).

## Mylar

Western comics only.

- Create the login.
- ComicVine API key.
- Comics folder `/data/comics`; turn on "rename files" so new issues get clean names.
- Torrent client: qBittorrent → Decypharr, label `mylar`; check folder `/data/downloads/decypharr/mylar`.
- Turn on GetComics.

## Komga

- Create the admin account.
- Libraries: Comics at `/data/comics`, Manga at `/data/manga`.
- Manga is filed by hand from `/data/downloads/decypharr/manga` into `/data/manga`, one folder per series:
  `<Series>/<Series> - Vol 01.cbz` for volumes, and a separate `<Series> (Chapters)/<Series> - Ch 185.cbz` series for
  chapters newer than the last volume (Komga sorts by filename, so they would otherwise list before the volumes).
  Drop chapters once a volume covers them.

## Jellyfin

- Run the setup wizard and create the admin account.
- Libraries: Movies at `/data/movies`, Shows at `/data/tv`.
- Playback: hardware acceleration VAAPI, device `/dev/dri/renderD128`.
- Plugins → Repositories: add `https://raw.githubusercontent.com/n00bcodr/jellyfin-plugins/main/manifest.json`, install
  Jellyfin Enhanced, restart. Set it up after Seerr (below).

## Seerr

Requests: search a title, hit Request, and Sonarr/Radarr fetch it.

- Sign in with the Jellyfin admin account, server `jellyfin`, port `8096`; enable both libraries.
- Add Sonarr (`sonarr:8989`) and Radarr (`radarr:7878`) with their API keys and default profiles.
- Users: give new users auto-approve.
- Copy the API key (Settings → General) into Jellyfin Enhanced, with URL `http://seerr.media.svc.cluster.local:5055`.
  The Request button then shows in Jellyfin, including the LG TV app.

## Dufs

Web file manager on the whole media dataset, for filing manga by hand (browse, upload, rename and move, delete).
It has no login of its own and can delete everything under `/data`, so Cloudflare Access is the only gate: publish
`files-home` in the tunnel and never add an Access bypass for it.

## Cloudflare

Hostnames live in the `sagnik_home` tunnel (Cloudflare dashboard), each pointing at `http://<app>.media.svc.cluster.local:<port>`.
Everything under the base domain is behind Cloudflare Access ("Home Users"); `tv-home` and `comics-home` have a bypass,
since TV and phone apps can't do the Access login (Komga has its own login).

- `tv-home` → Jellyfin
- `requests-home` → Seerr
- `comics-home` → Komga
- `tv-store-home` → Sonarr
- `movie-store-home` → Radarr
- `comics-store-home` → Mylar
- `indexer-home` → Prowlarr
- `downloads-home` → Decypharr
- `files-home` → Dufs (port 5000)
