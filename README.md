# Navidrome Compose App

Navidrome in one rootless container: a self-hosted music server for your own library, with a web UI and a Subsonic/OpenSubsonic API for phone and desktop clients. The database, artwork and transcoding caches, and plugins persist in the data directory (`DATA_ROOT`, default `./data`), and the library is mounted read-only. Built for ComposeDeck, published on loopback. Unofficial, no wrappers, no lock-in.

## Access

- UI: <http://localhost:4533> (or your `PORT_UI`)
- Tailscale: <https://navidrome.<tailnet>.ts.net/> when the Tailscale Service is configured (see Tailscale below)
- Published on `127.0.0.1` only.
- Music inside the container: `/music`, read-only.
- App data inside the container: `/data`.

## First run

1. Copy the environment template and point it at your library:

   ```sh
   cp -n .env.example .env
   ```

   `DATA_ROOT` holds the database, caches, and plugins (default `./data`); `MUSIC_PATH` accepts an absolute host path, or the default `./music` inside this folder. Use absolute paths to keep either outside this folder. `HOST_UID` and `HOST_GID` must match the account that owns the data directory and can read the library.

2. Start it in ComposeDeck, or from this folder:

   ```sh
   podman compose up -d
   ```

3. Open <http://localhost:4533> and create the first account. It becomes the admin; the first library scan starts automatically.

4. Add the server URL and that account to a client from the list below.

## Clients

- Android: Symfonium (paid, best offline support), Tempo, substreamer, DSub
- iOS: Amperfy, play:Sub, substreamer
- Desktop: Feishin, Supersonic
- Web: the built-in UI

## Configuration

`.env` is gitignored; `.env.example` is the template.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATA_ROOT` | `./data` | Host path for the database, caches, and plugins, mounted at `/data`. |
| `HOST_UID` | `1000` | Host UID that runs Navidrome and owns the data directory. |
| `HOST_GID` | `1000` | Host GID for the same account. |
| `MUSIC_PATH` | `./music` | Host path to the music library, mounted read-only at `/music`. |
| `PORT_UI` | `4533` | Host port for the web UI, published on loopback. |

`compose.yaml` sets `ND_MUSICFOLDER`, `ND_DATAFOLDER`, `ND_IMAGECACHESIZE` (500 MB), `ND_TRANSCODINGCACHESIZE` (2 GB) and `ND_ENFORCENONROOTUSER`. The UI and API are served at the root path. Uncomment `ND_JELLYFIN_ENABLED` to accept Jellyfin music clients such as Finamp and Jellify.

## Data

- `DATA_ROOT` (default `./data`) → `/data` — SQLite database, image and transcoding caches, plugins. Back it up with the container stopped; deleting it resets the instance.
- `MUSIC_PATH` (default `./music`) → `/music:ro` — music library.

Tag files with MusicBrainz Picard or beets before the first scan; Navidrome matches by tags, not folder names. `.nsp` smart playlists and `.m3u` playlists inside the library are imported on scan.

## Security

- The UI and API are published on `127.0.0.1` only.
- The UI and API require an account; the first one created is the admin.
- `ND_ENFORCENONROOTUSER` makes Navidrome exit if it starts as root. `user:` and Podman's `keep-id` mapping run it as UID 1000 and keep the data directory writable.
- Do not publish the port on all interfaces or forward it from the router. Use a private tunnel for remote access.

## Tailscale

Navidrome can be published through a Tailscale Service, which gives it the stable address `https://navidrome.<your-tailnet>.ts.net/` with no port or path. This uses the host's Tailscale client and the existing `127.0.0.1:4533` port.

A Tailscale Service host must authenticate with a tagged identity (not a user account) and run Tailscale 1.86 or later. Adding a tag to a node removes the associated user account, so use a server or another node you are comfortable tagging.

1. In the Tailscale admin console, open **Services**, choose **Advertise** → **Define a Service**, and create a service named `navidrome` with endpoint `tcp:443`. Its CLI name is `svc:navidrome`.
2. Verify the host is tagged (`sudo tailscale status --json | jq '.Self.Tags'`) and advertise Navidrome on the service:

   ```sh
   sudo tailscale serve --service=svc:navidrome --https=443 http://127.0.0.1:4533
   ```

3. Approve the host under **Services** → **svc:navidrome** → **Service hosts** if it is not auto-approved. If tailnet ACLs restrict access, allow devices to reach `svc:navidrome` on port 443.
4. Recreate the app so Navidrome serves the root path, then use `https://navidrome.<your-tailnet>.ts.net` as the server URL in the client. Replace `4533` if you changed `PORT_UI`. Only devices on the tailnet can connect; no router port forward is needed.

   ```sh
   podman compose up -d
   ```

If Navidrome was previously mounted at a subpath on the host's Tailscale Serve, remove that mount so the Service is the only route:

```sh
sudo tailscale serve --https=443 --set-path=/navidrome off
```

Tailscale Serve reaches Navidrome over the host loopback port at the root path, so no reverse proxy or base-path setting is required.

`tailscale funnel` gives a public URL, but it exposes the login page to the internet. Keep the admin password strong if you use it.

## Troubleshooting

`Permission denied` while Navidrome writes to `DATA_ROOT` means `HOST_UID`/`HOST_GID` do not match the folder owner, or Podman's `keep-id` mapping is missing. Run Compose as the folder owner. Under Docker, remove `userns_mode` (Docker rejects Podman's `keep-id` mode) and make the data directory writable by UID 1000.

The UI loads but the library is empty: `MUSIC_PATH` is wrong, the folder is not readable by the container user, or SELinux denied the bind mount. The logs name the failing path. The music mount already uses `:z` for SELinux; if the library path sits on a filesystem or label that still denies access, check its permissions and SELinux context.

`Address already in use` at startup means `PORT_UI` collides with another app. Change it in `.env` and recreate.

Logs: `podman compose logs -f navidrome`.

## Upgrade

Change the pinned tag in `compose.yaml`, then:

```sh
podman compose pull
podman compose up -d --force-recreate
```

`DATA_ROOT` survives. Back it up first and check the release notes for database or scan changes.

## Image and credits

Pinned to the official `navidrome/navidrome:0.65.0` image. Navidrome belongs to the [Navidrome project](https://github.com/navidrome/navidrome) and is licensed under the [GPL-3.0](https://github.com/navidrome/navidrome/blob/master/LICENSE). This compose app is unofficial and not affiliated with the Navidrome project. The icon comes from [selfhst/icons](https://github.com/selfhst/icons), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
