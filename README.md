# A Sovereign Homelab

<details>
  <summary>Screenshots</summary>

Taken on a demo install, where everything is made up: the people, the tasks, the documents, the notes and the route on the map. The photos are from NASA.

### adlerOS
![adlerOS](screenshots/adlerOS.webp)

### adlerOS, desktop mode
![adlerOS, desktop mode](screenshots/adlerOS-windows.webp)

### 4get
![4get](screenshots/4get.webp)

### Audiobookshelf
![Audiobookshelf](screenshots/Audiobookshelf.webp)

### Beszel
![Beszel](screenshots/Beszel.webp)

### BookStack
![BookStack](screenshots/BookStack.webp)

### CryptPad
![CryptPad](screenshots/CryptPad.webp)

### Dawarich
![Dawarich](screenshots/Dawarich.webp)

### Ghostfolio
![Ghostfolio](screenshots/Ghostfolio.webp)

### Gitea
![Gitea](screenshots/Gitea.webp)

### Glance
![Glance](screenshots/Glance.webp)

### Globnotes
![Globnotes](screenshots/Globnotes.webp)

### Immich
![Immich](screenshots/Immich.webp)

### Jellyfin
![Jellyfin](screenshots/Jellyfin.webp)

### Karakeep
![Karakeep](screenshots/Karakeep.webp)

### Kavita
![Kavita](screenshots/Kavita.webp)

### Kiwix
![Kiwix](screenshots/Kiwix.webp)

### Mealie
![Mealie](screenshots/Mealie.webp)

### Memos
![Memos](screenshots/Memos.webp)

### Monica
![Monica](screenshots/Monica.webp)

### Navidrome
![Navidrome](screenshots/Navidrome.webp)

### Nginx Proxy Manager
![Nginx Proxy Manager](screenshots/Nginx-Proxy-Manager.webp)

### Nomie
![Nomie](screenshots/Nomie.webp)

### Paperless-ngx
![Paperless-ngx](screenshots/Paperless-ngx.webp)

### Pi-hole
![Pi-hole](screenshots/Pi-hole.webp)

### qBittorrent
![qBittorrent](screenshots/qBittorrent.webp)

### Radicale
![Radicale](screenshots/Radicale.webp)

### Stremio
![Stremio](screenshots/Stremio.webp)

### Syncthing
![Syncthing](screenshots/Syncthing.webp)

### Vaultwarden
![Vaultwarden](screenshots/Vaultwarden.webp)

### Vikunja
![Vikunja](screenshots/Vikunja.webp)

### Yamtrack
![Yamtrack](screenshots/Yamtrack.webp)

</details>

> One script and ~30 apps that turn a Raspberry Pi (or any 64-bit Debian/Ubuntu box) into your own cloud: reachable from your devices anywhere, by nobody else.

![Containerization](https://img.shields.io/badge/Containerization-Docker-blue)
![Network](https://img.shields.io/badge/Network-Tailscale-black)
![Architecture](https://img.shields.io/badge/Architecture-ARM64%20%7C%20x86--64-orange)

New to self-hosting? Read the **[TL;DR](abstract.md)**. Installing for the first time? Follow the **[How-to-Use Guide](how-to-use.md)**.

## Quick Start

```bash
git clone https://github.com/spaceadler/homelab ~/homelab
cd ~/homelab && ./install.sh
```

```mermaid
flowchart TB
    run(["./install.sh"]) --> host["host: Docker, Tailscale,<br/>ufw + DOCKER-USER lockout"]
    host --> pick["pick apps<br/>(catalog.tsv)"]
    pick --> secrets["generate every secret<br/>(once, kept forever)"]
    secrets --> routes["render .env, nginx routes,<br/>Pi-hole wildcard"]
    routes --> up["start the apps"]
    up --> os["adlerOS home screen<br/>http://homelab.local"]
```

Run it again anytime: it's how you add apps, apply settings and update. It never stops or deletes anything.

## How It Works

```mermaid
graph TB
    classDef client fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff;
    classDef vpn fill:#00004B,stroke:#00004B,stroke-width:2px,color:#fff;
    classDef dns fill:#2C3E50,stroke:#34495E,stroke-width:2px,color:#fff;
    classDef proxy fill:#9B59B6,stroke:#6C3483,stroke-width:2px,color:#fff;
    classDef service fill:#2C3E50,stroke:#7F8C8D,stroke-width:2px,color:#fff;
    classDef blocked fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fff;

    User["📱 Your devices<br/>(phone, laptop)"]:::client
    VPN["🔒 Tailscale<br/>(WireGuard)"]:::vpn
    LAN["🏠 Home Wi-Fi / LAN"]:::blocked

    subgraph Host [" ⚡ Homelab host (100.x.y.z) "]
        PiHole["Pi-hole :53<br/>*.homelab.local → 100.x.y.z"]:::dns
        Nginx["Nginx :80<br/>gallery.* → :2283<br/>music.* → :4533 …"]:::proxy
        Serve["tailscale serve :443"]:::proxy
        Apps["Apps<br/>(one Docker stack each)"]:::service
        Vault["Vaultwarden<br/>127.0.0.1:4345"]:::service
    end

    User ==> VPN
    VPN -.->|"1. DNS"| PiHole
    VPN ==>|"2. http://gallery.homelab.local"| Nginx
    Nginx -->|"3. 100.x.y.z:port"| Apps
    VPN ==>|"https://machine.tailnet.ts.net"| Serve --> Vault
    LAN -.->|"✗ dropped by the firewall"| Host
```

1. **Name → machine:** Pi-hole's one wildcard record sends every `*.homelab.local` to this machine's Tailscale IP.
2. **Machine → nginx:** port 80, inside the WireGuard tunnel.
3. **nginx → app:** matched by name, forwarded to the app's port. `http://<tailscale-ip>:<port>` works too.

**Vaultwarden** is the exception: it gets real HTTPS through `tailscale serve`. **The router forwards no ports**, and the home LAN is firewalled out.

## The Apps

```mermaid
flowchart LR
    core["Core: Nginx · Pi-hole · Vaultwarden · adlerOS"]
    core --- sys["System<br/>Glance · Beszel · Cup"]
    core --- media["Media<br/>Immich · Stremio · Navidrome<br/>Jellyfin · Audiobookshelf · ViniPlay"]
    core --- know["Knowledge<br/>Globnotes · Memos · BookStack · Miniflux<br/>Karakeep · Kiwix · 4get"]
    core --- prod["Productivity<br/>Vikunja · Super Productivity · Radicale<br/>Paperless-ngx · CryptPad · Nomie · Matrix"]
    core --- life["Life<br/>Dawarich · Home Assistant · Monica · TREK<br/>AirTrail · Yamtrack · Ghostfolio · Maybe"]
    core --- files["Files<br/>Syncthing · File Browser · Gitea · qBittorrent"]
```

Core is always installed; the rest you pick by genre. On a new homelab with adlerOS, the apps [its own apps sit on](docs/apps.md#the-ones-adleros-sits-on) start out ticked. They aren't required, but **strongly recommended**: adlerOS's own apps show what's in them, and do little without. Every address, port and first login: **[docs/apps.md](docs/apps.md)**. The source of truth is [`containers/catalog.tsv`](containers/catalog.tsv).

## The Home Screen

`http://homelab.local` opens **[adlerOS](https://github.com/spaceadler/adleros)**, styled after umbrelOS: app pages per collection, widgets, a dock, search, Files, Live Usage, Settings and an App Store, all keyboard-drivable. It's **its own repo**: `install.sh` only fetches it into `containers/core/os/adleros/` and runs its installer. Skip it with `--no-adleros`.

```mermaid
flowchart TB
    os["adlerOS<br/>(no Docker, no root)"] -->|"writes a request"| q[("queue/")]
    q --> helper["helper (systemd)<br/>runs as you"]
    helper -->|"only actions in<br/>actions.json"| machine["apps · backup · update"]
```

A compromised home screen can only *ask* for one of those listed actions.

## Layout

```text
~/homelab/
├── install.sh          # set up, add apps, apply changes: run it anytime
├── homelab.env         # (generated) domain, timezone, storage path, app list
├── containers/         # catalog.tsv + one folder per app, by genre
├── storage/            # your files as plain folders: no hidden volumes
├── backup/             # (generated) dated copies from scripts/backup.sh
├── dev/ · mailbox/     # your repos · your unsorted-files inbox
├── scripts/            # backup.sh, renew-certs.sh, agent/actions.json
└── docs/
```

## Documentation

| Doc | What's in it |
|---|---|
| [docs/apps.md](docs/apps.md) | Every app's address and port, and how to log in the first time |
| [docs/operating.md](docs/operating.md) | Full directory tree, everyday commands, `install.sh` flags, Settings, the helper, the App Store |
| [docs/security.md](docs/security.md) | The security model and what to watch out for |
| [docs/tls.md](docs/tls.md) | HTTPS: Vaultwarden by default, every app with your own domain |
| [docs/backup.md](docs/backup.md) | 3-2-1 backup with Syncthing and an encrypted cloud; recovering on a new machine |
| [docs/adding-an-app.md](docs/adding-an-app.md) | The app-folder contract |
| [docs/hardware.md](docs/hardware.md) | The reference Raspberry Pi 4 build |
| [CODEMAP.md](CODEMAP.md) | Files, hub functions and the call graph, generated from the code |

## Credits

- **Home screen:** [adlerOS](https://github.com/spaceadler/adleros), which credits its design (after umbrelOS, reimplemented, no umbrelOS code or artwork), its font (Inter, SIL OFL) and its wallpapers (NASA, public domain).
- **App icons:** fetched at runtime from [dashboard-icons](https://github.com/homarr-labs/dashboard-icons). Each icon belongs to its app's project.

## Licence

This repo's own files (the install script, the compose files, the templates and the docs) are under the [MIT License](LICENSE), copyright spaceadler. Use them, change them and share them.

It doesn't cover the apps. Every app and image this repo downloads or starts belongs to its owners and stays under its own licence, with all rights reserved to them, and the same goes for their names, logos and icons, also in the screenshots. Check an app's licence before you use it for more than your own home.

- **adlerOS** is a separate repo under the [PolyForm Noncommercial License](https://github.com/spaceadler/adleros/blob/main/LICENSE), so it isn't MIT.
- **CryptPad:** [`infra.js.template`](containers/productivity/cryptpad/infra.js.template) comes from CryptPad and stays under [AGPL-3.0-or-later](https://www.gnu.org/licenses/agpl-3.0.html), copyright XWiki CryptPad Team and contributors.
- **Immich:** its [compose file](containers/media/immich/docker-compose.yml) is based on [Immich's official one](https://github.com/immich-app/immich), which is under AGPL-3.0.

---
*powered by logic, coffee, and many sleepless nights*
