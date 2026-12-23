# Cinemarr

A self-hosted Plex server with a hands-off request pipeline, packaged so it runs
the same on Linux, macOS and Windows. The only thing you install is Docker.

**What you get:** add a movie or show to your Plex Watchlist from your phone,
and it downloads, gets renamed and filed, and shows up in Plex on its own.

```
Plex Watchlist ─▶ Seerr ─▶ Radarr / Sonarr ─▶ Prowlarr (search)
                                │
                                ▼
                          qBittorrent ─▶ import into library ─▶ Plex
                     (stops at 100%, never seeds,
                      torrent deleted after import)
```

| App | What it does | Address |
|---|---|---|
| Plex | Streams your library | `http://<server-ip>:32400/web` |
| Seerr | Turns Watchlist adds into requests | `http://<BIND_IP>:5055` |
| Radarr / Sonarr | Find, download and file movies / TV | `:7878` / `:8989` |
| Prowlarr | Manages search sources (indexers) | `:9696` |
| FlareSolverr | Gets Prowlarr past Cloudflare checks | no page of its own |
| qBittorrent | Downloads | `:8080` |

---

## Requirements

- **Docker**
  - Linux: [Docker Engine](https://docs.docker.com/engine/install/) with the Compose plugin
  - macOS: [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - Windows: [Docker Desktop](https://www.docker.com/products/docker-desktop/) plus
    Ubuntu in WSL (step 0 below)
- A computer that stays on, with space for your media.

Linux gives the best results: Plex sees your devices directly, TVs find it
automatically, and GPU transcoding works. macOS and Windows work too, with the
limits listed under [Platform notes](#platform-notes).

---

## Quick start

### 0. Windows only: install Ubuntu

Open **PowerShell as administrator** (right-click → Run as administrator) and run:

```powershell
wsl --install
```

Restart the computer, then open **Ubuntu** from the Start menu and create a Linux
username and password when asked. (If `wsl --install` only prints help text, WSL
is already there: run `wsl --install -d Ubuntu` instead.) Docker Desktop connects
to Ubuntu automatically; if `docker` isn't found in Ubuntu, turn on Ubuntu under
Docker Desktop → Settings → Resources → WSL Integration.

Do everything below in the **Ubuntu** window, in your Linux home folder (`cd ~`),
not under `/mnt/c`. Files there are much faster for Docker, imports are instant,
and Plex notices new movies right away. You can browse them from Windows at
`\\wsl$\Ubuntu\home\<your-linux-user>\cinemarr`.

### 1. Get the files and run the setup

```bash
git clone https://github.com/lmart296/Cinemarr.git cinemarr
cd cinemarr
./setup.sh
```

It explains each step and asks before doing it:

1. Checks that Docker is installed and running.
2. Works out your settings: time zone, your home-network address and subnet,
   the user that should own the files (Linux), whether this is Docker Desktop
   (relay setup) or Linux (host networking), and a GPU if you have one (Linux).
   It asks where to keep settings and media, and whether other devices at home
   may open the web pages. Then it writes `.env`, readable only by you.
3. Linux with ufw: offers to let your home network reach Plex.
4. Starts the server (`docker compose up -d`).
5. Opens Plex in your browser and waits while you sign in with your Plex account
   (a free one is fine). Do it right away: until a new server is signed in, any
   device on your network could claim it. You don't pick any folders: as soon
   as you're signed in, the script adds the **Movies** and **TV Shows**
   libraries. Plex's "Media Library" setup page won't list them; just click
   Next, and they're on Plex's home screen afterwards.
6. Configures every app, Seerr included (see
   [What the bootstrap sets](#what-the-bootstrap-sets)).
   It asks for a username and two passwords: one for Radarr, Sonarr and Prowlarr,
   and a different one for qBittorrent (Radarr and Sonarr hand qBittorrent its
   password on every login, so it must not also open them). Nothing is saved, so
   keep both in your password manager. On a brand-new install it also asks for
   qBittorrent's temporary password; get it in another terminal with
   `docker compose logs qbittorrent | grep -i password`.

It's safe to run again at any time: it keeps your `.env`, only asks about what
changed (for example a new home-network address), and skips what's done.
`./setup.sh -y` accepts every default.

### 2. Add your search sources

**Prowlarr** (`http://<BIND_IP>:9696`) → Indexers → add your search sources.
They sync to Radarr and Sonarr automatically. The bootstrap has already set
them to need at least **10 seeders**; well-seeded releases are faster and far
less likely to be fake. (An indexer's own **Apps Minimum Seeders** setting, if
you fill it in, overrides that.) This is the only step left by hand.

#### Indexers behind Cloudflare

Some sites show a "checking your browser" page that blocks Prowlarr.
[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) starts with the
stack and gets past it. After adding indexers, run:

```bash
./setup.sh indexers
```

It tells you whether FlareSolverr is up, and adds the `flaresolverr` tag to
every indexer Prowlarr lists as using Cloudflare. No passwords needed, and it's
safe to run any time. (`./setup.sh` does the same at the end.)

- **The tag matters.** Prowlarr's test can pass while you're *adding* an
  indexer without it, and the indexer then gets blocked once it's saved.
- **Blocked, but not tagged by the script?** Open the indexer in Prowlarr, add
  the `flaresolverr` tag, and save. The tag is harmless on other indexers:
  Prowlarr calls FlareSolverr only when Cloudflare blocks it.
- **Tagged and still failing?** FlareSolverr can't solve every challenge.
  Run `./setup.sh update`, then check `docker compose logs flaresolverr`.

### 3. Test it

Add a public-domain film (for example *Night of the Living Dead*, 1968) to your
Plex Watchlist. Within a few minutes it should appear in Seerr → Radarr →
qBittorrent, stop at 100%, disappear from qBittorrent, and show up in Plex
(usually seconds after the import).

### Setting it up by hand

What `setup.sh` does, if you'd rather do it yourself:

1. `cp .env.example .env && chmod 600 .env`, then set at least `COMPOSE_FILE`
   (`compose.yaml` with Docker Desktop, `compose.yaml:compose.linux.yaml` with
   Docker Engine on Linux), `TZ`, `PUID`/`PGID` (Linux: `id -u`, `id -g`),
   `SERVER_IP` (required with Docker Desktop: Plex listens only on this address),
   and `BIND_IP`. `.env.example` explains each one.
2. `docker compose up -d`
3. Open `http://<SERVER_IP>:32400/web` (Linux: `http://localhost:32400/web`, or
   through `ssh -L 32400:localhost:32400 you@server` without a screen) and sign
   in. To skip the sign-in window entirely, put a token from
   [plex.tv/claim](https://plex.tv/claim) in `PLEX_CLAIM` before the first start
   (it works once and expires after 4 minutes; empty the line afterwards).
4. `docker compose run --rm bootstrap`

---

## What the bootstrap sets

| App | Settings |
|---|---|
| qBittorrent | Its own password (different from the other apps'); save path; **stop seeding at 100%**; UPnP off; skips programs, scripts, installers and archives inside torrents (`.exe`, `.scr`, `.lnk`, `.msi`, `.dmg`, `.pkg`, `.sh`, `.zip`, `.rar` and similar) |
| Radarr / Sonarr | Login required; root folder; qBittorrent with **remove after import**; renaming on (`Title (Year)`); 7-day recycle bin; subtitle files (`.srt`) imported along with the video; the **HD-1080p** profile and 1080p file sizes (see [Download quality](#download-quality)). They get no Plex token |
| Prowlarr | Login required; pushes indexers to Radarr and Sonarr; every indexer needs **10+ seeders**; FlareSolverr connected, and used for the indexers [that need it](#indexers-behind-cloudflare) |
| Seerr | Your Plex account as admin; Plex server and all its libraries; Radarr and Sonarr (HD-1080p profile, library folders) as defaults; your Plex Watchlist turns into requests, approved automatically; **nobody else can auto-request** (see [Who can request](#who-can-request)) |
| Plex | Scans for new files itself as soon as they change (no scheduled scans, so the media drive can sleep); secure connections **preferred**; media deletion off; DLNA off; home address `http://SERVER_IP:32400` published to your apps; remote access off (Linux: unless `PLEX_REMOTE_ACCESS=true`); Linux with Plex Pass: `LAN_SUBNET` marked as local |

---

## Download quality

Radarr and Sonarr both use a profile called **HD-1080p**, and Seerr requests
use it too:

| | |
|---|---|
| Allowed | Bluray-1080p, WEB-DL 1080p and WEBRip 1080p (TV also HDTV-1080p) |
| Not allowed | Remuxes, anything 4K (2160p), 720p or lower |
| Upgrades | On, until it has Bluray-1080p |

File sizes are limited **per hour of runtime**, so a 2-hour movie may be twice
these:

| | Minimum | Preferred | Maximum |
|---|---|---|---|
| WEB 1080p | 1 GB | 3 GB | 5 GB |
| Bluray-1080p | 2 GB | 4 GB | 7 GB |

A 2-hour Blu-ray release is therefore 4–14 GB, and a 40 GB remux is never picked.
(Radarr and Sonarr store these as MiB per minute; the bootstrap converts them.)

**Upgrading a movie.** When a better release turns up (say the Blu-ray after a
web release), Radarr upgrades on its own until it has Bluray-1080p. Movies still
waiting for one are listed under **Wanted → Cutoff Unmet**, not under
**Missing**, which only lists movies with no file at all. To pick a release
yourself, open the movie → **Interactive Search** → choose one; it replaces the
old file (which stays in the 7-day recycle bin).

**Why 4K is off.** A 4K file small enough to be practical often looks worse than
a good 1080p release, while a full-quality one is 20–60 GB or more. 4K releases
are also nearly always HEVC, often with HDR, which many TVs, streaming sticks and
servers can't play or convert smoothly.

**One movie in 4K.** In Radarr open the movie → **Edit** → set **Quality
Profile** to **Ultra-HD** → **Save**, then **Search**. That profile's sizes
aren't limited by the bootstrap and it accepts 4K remuxes, so expect large files.
In Sonarr the same works per series.

**Big TV shows can fill a drive.** The size limits apply per hour of runtime,
not per show. A long-running show with 300+ episodes stays within every limit
and still takes hundreds of GB (300 × 45 minutes at 3 GB per hour is about
675 GB). And adding a show to your Plex Watchlist requests **every season**.
For long shows, request them in Seerr instead and pick only the seasons you
want, or open the series in Sonarr and unmonitor the seasons you don't want
before it searches.

**x265/HEVC and older devices.** Many 1080p releases are x265 (HEVC). Older
Rokus and similar devices can't play HEVC directly, so Plex converts it while you
watch, and on a slow CPU that stutters. x264 releases play directly almost
everywhere.

---

## Who can request

**Signing in to Seerr** uses your **Plex account**, not the passwords the
bootstrap asked for. Those only open Radarr, Sonarr and Prowlarr (one password)
and qBittorrent (the other).

**Auto-requests come from your Watchlist only.** Seerr can turn the Plex
Watchlist of *every* Plex user it knows about into requests, for example friends
you share your server with who sign in to Seerr. That needs Seerr's
**Auto-Request** permission, so the bootstrap keeps it to you:

- **Settings → Users → Default Permissions** never includes Auto-Request, so new
  users can request by hand (and you approve) but their Watchlists do nothing.
- Each run, Auto-Request is removed from every other user, and any other
  **admin** gets a warning: admins pass every permission check, so their
  Watchlist would still request.

**A movie you don't remember adding?** Open **Requests** in Seerr: each request
shows who it was **requested by**. If it says you, something signed in as you
added it to your Plex Watchlist: a shared TV, a friend's phone, an old device.

- Turn on **two-factor authentication** for your Plex account
  ([app.plex.tv](https://app.plex.tv) → Account settings → Security).
- Check [app.plex.tv](https://app.plex.tv) → Settings → **Authorized Devices**
  and remove anything you don't recognise. Changing your Plex password with
  "sign out connected devices" removes them all at once.

---

## Folder layout

Everything lives under two folders, set in `.env`:

```
config/             app settings and databases (back this up)
data/
  media/movies/     your movie library      ← Plex reads this (read-only)
  media/tv/         your TV library         ← Plex reads this (read-only)
  torrents/         downloads in progress   ← only qBittorrent writes here
  recycle/          replaced files, kept 7 days
  incoming/         movies you copy in yourself (see below)
```

The two library folders can be anywhere inside `DATA_DIR`: set `MOVIES_DIR` and
`TV_DIR` in `.env` (relative to `DATA_DIR`, e.g. `Videos/Movies` and
`Videos/TV Shows`). Everything (Radarr, Sonarr, Plex, Seerr) follows them.

The `init` step never changes files in your library. It only makes sure the
stack's user owns the library **folders** themselves (and the folders above
them), adding read/write for that user and its group, never for anyone else.

**Bringing a whole existing library:** point `DATA_DIR` at its drive and
`MOVIES_DIR`/`TV_DIR` at its folders (or move it into `data/media/movies` and
`data/media/tv`). Then in Radarr/Sonarr use **Library Import** with
**Monitor: None** so they don't re-download what you have.

### Adding movies you already have

For a few files (a disc you ripped, a friend's copy), there's a drop folder:
`incoming/` inside `DATA_DIR` (`data/incoming` with the defaults). Radarr and
Sonarr can see it; Plex and qBittorrent can't. It's group-writable and setgid,
so anything copied in belongs to the stack's group, and closed to other users
on the server. To copy into it over the
network, your login on the server must be the stack's user (`PUID`) or in its
group (`PGID`): `sudo usermod -aG <that group> <you>`, then log in again.

**1. Copy the files in**, one folder per movie, from another computer:

```bash
# macOS / Linux
scp -r "Movie Title (2001)" you@server:/srv/media/incoming/
scp -i ~/.ssh/id_ed25519 -r "Movie Title (2001)" you@server:/srv/media/incoming/
```

```powershell
# Windows PowerShell (scp is built into Windows 10 and 11)
scp -r "C:\Users\you\Videos\Movie Title (2001)" you@server:/srv/media/incoming/
scp -i "$env:USERPROFILE\.ssh\id_ed25519" -r "C:\Users\you\Videos\Movie Title (2001)" you@server:/srv/media/incoming/
```

(Replace `/srv/media` with your `DATA_DIR`.)

**2. Add the movie to Radarr first.** Radarr's **Manual Import** only matches
files to movies Radarr already knows. For each one: **Movies → Add New**,
search for it, **untick** "Start search for missing movie", and add it.

**3. Import it.** Open the movie in Radarr → **Manual Import** → choose
`/data/incoming` → check the match → set the import mode to **Move** →
**Import**. Radarr renames it and moves it into the library, and Plex picks it
up within seconds.

Alternatively, put each movie in its own folder straight inside the library
folder and use **Movies → Library Import**, which adds and matches them in one
go (the files stay where they are, unrenamed).

**4. Clean up the leftovers** (`.nfo`, `.jpg`, `.txt` and empty folders that
came with the movie). Check what would go first, then delete:

```bash
find /srv/media/incoming -type f \( -iname '*.nfo' -o -iname '*.jpg' -o -iname '*.txt' \) -print
find /srv/media/incoming -type f \( -iname '*.nfo' -o -iname '*.jpg' -o -iname '*.txt' \) -delete
find /srv/media/incoming -mindepth 1 -type d -empty -delete
```

For TV, the same works in Sonarr (add the series first, then **Manual Import**
from its page).

Keep downloads and media on the **same drive** (both under `DATA_DIR`). Imports
are then instant hardlinks instead of slow copies.

### Media on its own drive (Linux)

**Use ext4, not NTFS or exFAT.** A drive formatted on Windows works, but on
Linux it's fragile: after an unclean shutdown an NTFS drive gets marked "dirty"
and Linux refuses to mount it, and the kernel's NTFS driver can fail on large
writes ("failed to extend initialized size"), freezing qBittorrent. ext4 has
neither problem, and it supports the hardlinks that make imports instant.

**Refuse to start without the drive.** If the drive isn't mounted, `DATA_DIR`
is just an empty folder, and the apps would start against it as if your library
were gone. To prevent that, create a marker file on the mounted drive and turn
on the check in `.env`:

```bash
sudo touch /mnt/media/.cinemarr-data      # your DATA_DIR, with the drive mounted
# then in .env:  REQUIRE_DATA_MARKER=true
```

`docker compose up -d` (and `./setup.sh`) now stop with `init: refusing to run:
/data/.cinemarr-data is missing` when the drive isn't there.

That check runs when you start the stack. After a **reboot**, though, Docker
restarts the containers by itself, without the check. To cover that too, make
Docker wait for the drive (replace the path with yours):

```bash
sudo systemctl edit docker
# add these two lines in the editor, then save:
#   [Unit]
#   RequiresMountsFor=/mnt/media
```

Docker then only starts once the drive is mounted. The trade-off: if the drive
can't be mounted, Docker doesn't start at all, including any other containers
you run.

---

## Security model

The guiding rule: **assume any one app could be compromised, and limit what it
could reach.**

| Protection | How |
|---|---|
| Nothing exposed to the internet by default | Only Plex listens beyond `BIND_IP`, and remote access is off. Don't port-forward anything. On Linux, with Plex Pass and remote streaming wanted, forward only TCP 32400. On macOS/Windows never forward it: every connection reaches Plex through the `plex-lan` relay and looks local, so remote access isn't supported there. The relay listens only on `SERVER_IP` (IPv4), not on IPv6 or other networks such as café Wi-Fi. For the same reason, never add anything to Plex's "List of IP addresses and networks that are allowed without auth" on macOS/Windows: it would let every device, internet ones included, in as you. |
| Web UIs stay private | Bound to `BIND_IP` (default `127.0.0.1`). Docker bypasses host firewalls, so this binding is what keeps them off the network. |
| Plex can't damage your media | The library is mounted **read-only** into Plex. Media deletion is off. |
| The torrent client is boxed in | qBittorrent only sees the downloads folder, never your library or settings, and has its own password, so it can't log into the other apps. No inbound peer port is opened. (Imported files are hardlinks: until Radarr/Sonarr remove the finished torrent, qBittorrent still shares the files it downloaded.) |
| Risky files are skipped | Programs, scripts, installers and archives inside torrents aren't downloaded. Radarr/Sonarr only import video files. |
| No privilege escalation | Every app runs as your user (`PUID`) from the start, with a read-only system, no Linux capabilities and `no-new-privileges`. |
| Logins everywhere | Every web UI requires a sign-in: a username and password, or your Plex account for Seerr (the bootstrap finishes Seerr's setup, so nobody else can claim it). |
| Optional VPN for torrents | `compose.vpn.yaml` adds a kill switch: if the VPN drops, qBittorrent can't reach the internet. |

**Keys to your Plex account.** Radarr and Sonarr never get your Plex sign-in
token: instead of them telling Plex to scan after each import, Plex watches the
library itself and picks up new files within seconds. Seerr does
hold your Plex sign-in (the bootstrap gives it the server's, which Seerr needs to
read your Watchlist), so treat `config/seerr` as private. Turn on
two-factor authentication for your Plex account.

### Recommended host hardening (Linux)

These live outside Docker, so they're up to you:

```bash
# Automatic security updates
sudo apt install -y unattended-upgrades && sudo dpkg-reconfigure -plow unattended-upgrades

# Firewall: SSH and Plex from your LAN only (adjust the subnet)
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 32400 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 32410:32414 proto udp   # TVs finding Plex
sudo ufw allow from 172.16.0.0/12 to any port 32400 proto tcp          # the other containers
sudo ufw enable
```

Only with Plex Pass remote streaming (and TCP 32400 forwarded on your router),
widen the Plex rule to `sudo ufw allow 32400/tcp`.

Also: use SSH keys and set `PasswordAuthentication no` in `/etc/ssh/sshd_config`,
and turn on two-factor authentication for your Plex account.

**Saving power (optional):** [docs/linux-power.md](docs/linux-power.md) covers
spinning the media drive down, powertop, headless-by-default with a desktop on
demand, and how to check what keeps the drive awake. It's all host-level; none
of it is in the compose files.

---

## Updating

```bash
./setup.sh update
```

It pulls new versions, restarts the apps and offers to delete the old images
(by hand: `docker compose pull && docker compose up -d && docker image prune -f`).
Run it monthly, or schedule `./setup.sh update -y` (cron on Linux/macOS; on
Windows, Task Scheduler running `wsl -d Ubuntu -- ~/cinemarr/setup.sh update -y`).
Seerr and gluetun follow their `v3` releases; a new major version is a
deliberate change to `compose.yaml`.

`./setup.sh update` also recreates the `plex-lan` relay, because Compose doesn't
notice changes to its settings on its own (by hand:
`docker compose up -d --force-recreate plex-lan`).

**Back up** the `config/` folder occasionally. It holds all app settings.

---

## Tearing it down

Your media is never inside a container; it's plain files in a folder on your
computer. Tearing down the server leaves them where they are.

**1. Stop and remove the server.** From the project folder:

```bash
docker compose down              # stops and removes all the containers
docker compose down --rmi all    # same, and also deletes the downloaded images
```

Nothing under `DATA_DIR` or `CONFIG_DIR` is touched. To run it again later,
`docker compose up -d` picks up where you left off.

**2. Find your files.** The two folders are set in `.env`:

```bash
grep -E '^(DATA_DIR|CONFIG_DIR)=' .env      # Windows: findstr "DATA_DIR CONFIG_DIR" .env
```

With the defaults they're inside the project folder:

| Folder | What's in it | What to do with it |
|---|---|---|
| `data/media/movies`, `data/media/tv` | **Your library**, already named and sorted (`Movie (Year)/Movie (Year).mkv`) | Keep it. Copy it anywhere, or point any media player at it. |
| `data/torrents` | Unfinished or leftover downloads | Safe to delete. Finished files there are hardlinks to the library copy, so deleting them doesn't delete your movies. |
| `data/recycle` | Files Radarr/Sonarr replaced or removed in the last 7 days | Check it, then delete. |
| `config/` | App settings, Plex watch history and artwork | Delete it, or keep it to restore the server exactly as it was. |

**3. Move your library out before deleting the project folder.** With the
default `DATA_DIR=./data`, your media is *inside* the project folder, so
deleting the folder deletes your movies too. On Linux, if deleting `config/`
says "permission denied", use `sudo rm -rf config`.

**4. Optional: remove the server from your Plex account.** At
[app.plex.tv](https://app.plex.tv) → Settings → **Authorized Devices**, filter
by **Servers**, and remove it. Your TVs and phones then stop listing it.

---

## Optional: use a Plex you already run on the host (Linux)

If Plex is already installed on the server as a normal package (for example
Ubuntu's `plexmediaserver`), the stack can use it instead of its own Plex
container.

**1. Turn it on in `.env`:**

```bash
COMPOSE_FILE=compose.yaml:compose.linux.yaml:compose.external-plex.yaml
DATA_DIR=/srv/media                   # must be an absolute path here
MOVIES_DIR=Videos/Movies              # wherever your libraries already are
TV_DIR=Videos/TV Shows
# Only if Plex's data isn't in the Ubuntu package's usual place:
#PLEX_PREFS_DIR=/var/lib/plexmediaserver/Library/Application Support/Plex Media Server
# Only if Plex sees the drive at a different path than DATA_DIR:
#PLEX_DATA_DIR=/srv/media
```

then `docker compose up -d --remove-orphans` (which also removes an old Plex
container) and `docker compose run --rm bootstrap`.

**What changes:**

- No Plex container (and no `plex-lan` relay). Radarr, Sonarr and Seerr reach
  your Plex at `host.docker.internal:32400`, which is the host itself.
- Plex doesn't need to reach the stack at all: it notices new files in the
  library folders on its own.
- `setup.sh` skips the Plex sign-in; sign in to your Plex as you normally do.
- The bootstrap still configures your Plex: libraries (it keeps the ones you
  have), scanning on change only, DLNA off, secure connections preferred, and
  **remote access off** unless `PLEX_REMOTE_ACCESS=true` in `.env`. Set that
  first if you stream away from home.
- To read Plex's sign-in token, the bootstrap mounts Plex's `Preferences.xml`
  read-only. A native Plex usually keeps that file private, so the bootstrap
  then asks you to paste the token (and shows the `sudo grep` command that
  prints it). It's used for that run only, never saved.

**Firewall (ufw).** Traffic from the containers to the host's Plex is ordinary
incoming traffic for ufw, so allow it alongside your home network:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 32400 proto tcp   # your devices
sudo ufw allow from 172.16.0.0/12 to any port 32400 proto tcp    # the containers
```

(The web UIs are different: Docker publishes their ports past ufw entirely,
which is why they're bound to `BIND_IP` instead.)

**Plex must be able to read the downloads.** The apps run as `PUID`:`PGID`;
Plex runs as its own `plex` user. Imports are hardlinks, so the library file is
the same file qBittorrent wrote, with its owner and permissions. The apps
create files readable by everyone (`644`), so Plex can read them. If your
library is locked down to a group (folders `750`, files `640`), give Plex that
group and make new folders inherit it:

```bash
sudo usermod -aG <PGID's group> plex          # e.g. media
sudo find /srv/media/Videos -type d -exec chmod g+s {} +
sudo systemctl restart plexmediaserver
```

### Optional: hardening the native Plex

This is an example of sandboxing the Plex package with systemd, not something
the stack needs. Adapt the paths, then check Plex still starts and plays
(`journalctl -u plexmediaserver -f`).

`sudo systemctl edit plexmediaserver`, then add:

```ini
[Unit]
# Wait for the media drive instead of failing in a loop without it.
RequiresMountsFor=/srv/media

[Service]
NoNewPrivileges=yes
ProtectSystem=strict
ReadWritePaths=/var/lib/plexmediaserver
ProtectHome=yes
# Hide everything under /srv, then show only the library, read-only
# (not the downloads or incoming folders).
TemporaryFileSystem=/srv:ro
BindReadOnlyPaths=/srv/media/Videos
```

Check the result with `systemd-analyze security plexmediaserver`: the exposure
score should drop well below the unhardened one.

To stop a compromised Plex from reaching other devices at home, ufw can block
**new** connections from the `plex` user into your network, while still
allowing DNS to your router, broadcasts, and Plex's discovery (GDM). Replies to
your TVs and phones are unaffected. Add before the final `COMMIT` in
`/etc/ufw/before.rules` (adjust the addresses), then `sudo ufw reload`:

```
# Plex may not open new connections into the LAN (except DNS, broadcast, GDM)
-A ufw-before-output -m owner --uid-owner plex -d 192.168.1.1 -p udp --dport 53 -j ACCEPT
-A ufw-before-output -m owner --uid-owner plex -d 192.168.1.1 -p tcp --dport 53 -j ACCEPT
-A ufw-before-output -m owner --uid-owner plex -d 192.168.1.255 -j ACCEPT
-A ufw-before-output -m owner --uid-owner plex -p udp --dport 32410:32414 -j ACCEPT
-A ufw-before-output -m owner --uid-owner plex -d 192.168.1.0/24 -m conntrack --ctstate NEW -j REJECT
```

This also stops Plex from reaching anything else on your network you might
want it to, such as a NAS or a DLNA renderer.

**Already running these apps from your own compose file?**
[docs/migrate-existing-server.md](docs/migrate-existing-server.md) walks
through moving such a server onto this repo, keeping every app's settings and
the library where it is, with a rollback.

---

## Optional: VPN for downloads

1. Pick a WireGuard VPN provider that
   [gluetun supports](https://github.com/qdm12/gluetun-wiki).
2. Fill in the `VPN_*` values in `.env`.
3. Add `:compose.vpn.yaml` to the end of `COMPOSE_FILE`.
4. `docker compose up -d --remove-orphans`
5. Check: `docker compose logs gluetun | grep -i "public ip"` should show the VPN's
   address, not yours. Then check qBittorrent itself:
   `docker compose exec qbittorrent wget -qO- https://ipinfo.io/ip` should print
   the same VPN address.
6. Optional second layer: in qBittorrent → Settings → Advanced, set
   **Network interface** to `tun0`, so it can't send anything outside the tunnel
   even if the firewall were changed.

Nothing else changes; Radarr and Sonarr keep using the host name `qbittorrent`.

---

## Troubleshooting

**TV or browser says the server is offline, or a TV at home asks for a "Remote
Watch Pass".**
Many ISP routers (AT&T, Comcast and others) block a DNS trick Plex relies on,
called DNS rebinding protection. Your device can't find the server's local
address, falls back to your public IP, and Plex treats it as remote. Fix it on
the affected device by setting its DNS server to `1.1.1.1` (Cloudflare) or
`8.8.8.8` (Google). Check whether you're affected:

```bash
# Replace with your server's IP (dashes) and Plex ID. Find the ID with:
#   docker compose exec plex sh -c "echo | openssl s_client -connect 127.0.0.1:32400 2>/dev/null | openssl x509 -noout -ext subjectAltName"
nslookup 192-168-1-50.<your-id>.plex.direct            # via your router
nslookup 192-168-1-50.<your-id>.plex.direct 1.1.1.1    # via Cloudflare
```

If the first returns nothing and the second returns your server's IP, change DNS
on your TVs and computers. This also matters for privacy: without it, devices
fall back to plain `http://`, and anyone on your Wi-Fi could read their Plex
sign-in tokens.

**A TV or phone lists the new server but says it's unavailable.** The app is
still using what it learned from your Plex account before the server was set
up. Sign out of the Plex app on that device and sign back in (restarting the
app isn't enough). Also run the bootstrap first: on macOS/Windows it's what
tells your apps the server's home address (`SERVER_IP`).

**Bootstrap can't log into qBittorrent.** After several failed logins qBittorrent
temporarily bans the address. Run `docker compose restart qbittorrent` and try again.

**Radarr says the download folder doesn't exist.** Run `docker compose up -d`
again; the `init` step recreates missing folders.

**`init: refusing to run: /data/.cinemarr-data is missing`.** The media drive
isn't mounted (or the marker was never created on it); see
[Media on its own drive](#media-on-its-own-drive-linux). Check with
`findmnt /mnt/media` (your `DATA_DIR`), mount it, then `docker compose up -d`.

**`init: refusing to run` (anything else).** `CONFIG_DIR` or `DATA_DIR` in
`.env` points at a folder that looks like a system or home folder (it contains
`etc`, `bin`, `usr` or `.ssh`), or one of the stack's folders is a symlink. The
setup hands those folders to `PUID`, so point them at folders used only by this
stack.

**An NTFS drive won't mount: "volume is dirty".** This happens after an unclean
shutdown. The proper repair is `chkdsk /f` on a Windows PC. On Linux,
`sudo ntfsfix -d /dev/sdX1` (your partition; the drive must not be mounted)
clears the flag if the volume can be fixed, but it's
[not a full chkdsk](https://manpages.ubuntu.com/manpages/noble/man8/ntfsfix.8.html).
Moving the media to ext4 avoids this for good.

**qBittorrent froze, or the logs say "failed to extend initialized size".**
`docker compose ps` shows qBittorrent as `unhealthy` when its web page stops
answering. Run `docker compose restart qbittorrent`. That message comes from the
kernel's NTFS driver failing a large write; it can come back on NTFS, so move
`DATA_DIR` to an ext4 drive.

**A file you copied in doesn't show up in Plex, or won't play.** Plex can only
see files it's allowed to read, and files from cameras, phones or AirDrop are
often private to your user. From the project folder, run:
`chmod -R a+rX data/media` (macOS/Linux), then in Plex use **Scan Library Files**.
On Linux you can instead give the files to `PUID`:
`sudo chown -R $(id -u):$(id -g) data/media`.

**A new download is in the library folder but not in Plex.** Plex only scans
when it sees a file change, with no scheduled scans, so the media drive can
sleep. If a change was missed (for example after the drive was remounted), use
**Scan Library Files** on that library in Plex.

**The drive is filling up.** Find out where the space went (replace
`/srv/media` with your `DATA_DIR`):

```bash
df -h /srv/media                                         # how full the drive is
sudo du -h --max-depth=2 /srv/media | sort -h | tail -20 # biggest folders
```

- If `du /srv/media/torrents/*` says "No such file or directory" even though
  the folder isn't empty, your user can't read it, so the shell can't expand
  the `*`. Let root expand it: `sudo sh -c 'du -sh /srv/media/torrents/*'`.
- A drive that came from Windows may hold a hidden `$RECYCLE.BIN` with old
  deleted files: `sudo du -sh '/srv/media/$RECYCLE.BIN'` (keep the single
  quotes). If you don't need them, `sudo rm -rf '/srv/media/$RECYCLE.BIN'`.
- Very large files are usually remuxes from before the size limits:
  `sudo find /srv/media -type f -size +30G -printf '%s\t%p\n' | sort -n`.
  To replace one, open it in Radarr → **Interactive Search** and pick a
  smaller 1080p release. The old file goes to `recycle/` for 7 days; delete it
  there to get the space back sooner.
- If `df` shows the drive full but `du` can't find the space, a program still
  has deleted files open: `sudo lsof +L1` lists them. Restart that container
  (often `docker compose restart qbittorrent`) and the space comes back.

**Library Import shows empty matches.** Reload the page and scroll slowly; Radarr
matches in batches. Unmatched rows can be fixed by searching in the Movie column.

---

## Platform notes

| | Linux | macOS | Windows |
|---|---|---|---|
| Runs the full stack | Yes | Yes | Yes |
| TVs find Plex automatically | Yes (with ufw, allow UDP 32410-32414 from your LAN) | Apps signed in to your Plex account find it (set `SERVER_IP`) | Same as macOS |
| Plex knows devices are local | Yes | Yes, through the `plex-lan` relay | Same as macOS |
| Remote streaming (Plex Pass) | Optional | Not supported | Not supported |
| GPU transcoding | Yes (`compose.gpu.yaml` and `RENDER_GID`, needs Plex Pass) | No | No |
| Instant hardlink imports | Yes | Yes | Yes, with files inside Ubuntu (not `/mnt/c`) |

**Why macOS/Windows use a relay:** Docker Desktop runs containers in a small VM
and hides each device's address, so Plex would see every TV and phone as one
outside address. It would then treat them as remote (asking for a Remote Watch
Pass) and refuse the first sign-in. The `plex-lan` service passes connections
through Plex's own Docker network, which Plex counts as local. The catch is that
internet connections would look local too, which is why remote access stays off
on these systems, the relay listens only on `SERVER_IP`, and 32400 must never be
port-forwarded.

On Windows, keep the project and `DATA_DIR` inside Ubuntu (your Linux home
folder). A folder on a Windows drive (`/mnt/c`, `/mnt/d`) works but is slower,
imports become copies, and Plex may not notice new files on its own (use **Scan
Library Files** in Plex when that happens).
Untested so far: whether Windows Firewall lets other devices reach Plex without
a prompt. If TVs can't connect, allow Docker Desktop through the firewall for
private networks.

Docker Desktop on **Linux** behaves like macOS (relay setup, no host
networking); `setup.sh` detects it and picks the right files.

### Outside the US

- **Plex itself:** Plex is a US company. In countries under US sanctions, Plex
  sign-in and services may not work at all, and some Plex features (its free
  movies, Live TV) are unavailable in more countries, such as Iran, Syria, Cuba,
  North Korea and the UAE.
- **Blocked services:** some countries or networks block Docker Hub or GitHub's
  image registry (so the apps can't download), the movie databases the apps use
  for titles and posters (TMDB and others), or torrent sites at the ISP level.
  Symptoms are `docker compose pull` failing, missing posters, or indexers that
  never answer.
- **No port forwarding (CGNAT):** many ISPs, especially outside the US, share
  one public address between customers, so you can't forward a port and Plex
  remote access won't connect directly. Everything at home works normally.

---

## A note on legality

This software is legal. Whether using it is legal depends on what you download.
Downloading copyrighted movies and shows you don't have the rights to is copyright
infringement in most countries, whether or not you seed, and BitTorrent shares
pieces with other peers while downloading. Public-domain and openly licensed
works are fine. You're responsible for what you point it at.

Enforcement and penalties vary a lot by country. In Germany, rights holders'
law firms routinely send settlement letters (*Abmahnungen*) demanding hundreds
of euros or more per title. In Japan, knowingly downloading pirated video or
music has been a crime since 2012, punishable by up to two years in prison or a
¥2 million fine. VPNs, including the optional one here, are restricted or
illegal in some countries. Check the law where you live.

## License

MIT. See [LICENSE](LICENSE).
