# Apps, addresses and first logins

← [README](../README.md)

## The apps and their addresses

Core apps are always installed; everything else you pick in
`install.sh`'s menu, by genre. The first time, the ones
[adlerOS's own apps sit on](#the-ones-adleros-sits-on) are already ticked, and strongly
recommended. Addresses below use the default domain,
`homelab.local`. **Port** is the direct `http://<tailscale-ip>:<port>`
address. This list is generated from
[`containers/catalog.tsv`](../containers/catalog.tsv), which is also what the
installer reads.

### Core (always installed)

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Nginx | Reverse proxy: turns `<app>.<domain>` into the right port | - | 80 |
| Pi-hole | DNS for `<app>.<domain>`, plus ad blocking | `http://dns.homelab.local` | 8081 |
| Vaultwarden | Password manager | `https://<machine>.<tailnet>.ts.net` (`vault.homelab.local` redirects) | 4345 (this machine only) |
| adlerOS | Home screen with every app you installed, behind a password | `http://os.homelab.local` (and `http://homelab.local`) | 8686 |

### System

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Glance | Dashboard of widgets: feeds, calendar, containers | `http://home.homelab.local` | 8080 |
| Beszel | CPU, RAM, disk and container monitoring | `http://stats.homelab.local` | 8042 |
| Cup | Shows which container images have updates | `http://cup.homelab.local` | 9898 |

### Media

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Immich | Photos and videos, with phone backup | `http://gallery.homelab.local` | 2283 |
| Stremio | Streaming server for the Stremio apps | `http://watch.homelab.local` | 5543 |
| Navidrome | Music streaming (Subsonic apps work too) | `http://music.homelab.local` | 4533 |
| Jellyfin | Films and series, streamed to every device | `http://media.homelab.local` | 8096 |
| Audiobookshelf | Audiobooks, podcasts and e-books | `http://audiobook.homelab.local` | 13378 |
| ViniPlay | Live TV with a TV guide and recordings | `http://tv.homelab.local` | 8998 |

### Knowledge

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Globnotes | Markdown notes in storage/Notes (Obsidian-compatible) | `http://notes.homelab.local` | 8487 |
| Memos | Quick thoughts, Twitter-style | `http://memos.homelab.local` | 5230 |
| BookStack | Wiki: shelves, books, chapters, pages | `http://books.homelab.local` | 6875 |
| Miniflux | Feed reader for the sites you follow | `http://news.homelab.local` | 8390 |
| Karakeep | Bookmarks that archive the page itself | `http://bookmarks.homelab.local` | 3786 |
| Kiwix | Offline Wikipedia and other .zim archives | `http://wiki.homelab.local` | 8092 |
| 4get | Private metasearch engine | `http://search.homelab.local` | 9364 |

### Productivity

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Vikunja | Tasks, Kanban, Gantt | `http://todo.homelab.local` | 3456 |
| Super Productivity | Time blocking and planning, synced over WebDAV | `http://schedule.homelab.local` | 5432 |
| Radicale | Calendar and contacts (CalDAV/CardDAV) | `http://cal.homelab.local` | 5222 |
| Paperless-ngx | Scanned documents with OCR and search | `http://docs.homelab.local` | 8302 |
| CryptPad | End-to-end encrypted office suite (needs [HTTPS](tls.md)) | `http://workspace.homelab.local` | 7000 |
| Nomie | Life and mood tracking | `http://track.homelab.local` | 5005 |
| Matrix | Your chats in one place: WhatsApp, Instagram, Telegram, Signal, Discord (needs [HTTPS](tls.md)) | `http://chats.homelab.local` | 8778 |

### Life

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Dawarich | Location history (Google Timeline replacement) | `http://timeline.homelab.local` | 3001 |
| Home Assistant | Smart home: lights, heating, sensors | `http://house.homelab.local` | 8123 |
| Monica | Personal CRM: the people in your life | `http://people.homelab.local` | 8181 |
| TREK | Trip planner | `http://trips.homelab.local` | 3210 |
| AirTrail | Flight log | `http://fly.homelab.local` | 9478 |
| Yamtrack | Movies, shows, anime, books and games you've watched/read/played | `http://catalogue.homelab.local` | 2143 |
| Ghostfolio | Investment portfolio and net worth | `http://assets.homelab.local` | 3333 |
| Maybe | Budgeting and expenses | `http://budget.homelab.local` | 13400 |

### Files

| App | What it's for | Address | Port |
| --- | --- | --- | --- |
| Syncthing | Keeps folders in sync across your devices | `http://sync.homelab.local` | 8384 |
| File Browser | Web file manager for the whole homelab folder | `http://storage.homelab.local` | 8090 |
| Gitea | Git server (SSH on port 222) | `http://git.homelab.local` | 3000 |
| qBittorrent | Torrent client, downloads to storage/Downloads | `http://qb.homelab.local` | 6420 |

A few apps answer on a second name or port as well: CryptPad's sandbox at
`workspacesb.`, Nomie's database at `trackdb.` (CouchDB, port 5984),
Stremio's streaming server on port 11470, and Gitea's SSH on port 222.

### The ones adlerOS sits on

**Install these if you want to use adlerOS properly.** Nothing breaks without them,
and adlerOS runs with none of them. But most of its own apps show what's in one of
these, so without them you pretty much have a home screen: no albums in Gallery, no
search inside your documents, no calendar shared with your phone, and nothing at all in
Places and Home. Your data stays in each app, with its own accounts.

| In adlerOS | Shows what's in |
| --- | --- |
| Music | Navidrome |
| Gallery | Immich |
| Places | Dawarich |
| Documents | Paperless-ngx |
| Calendar | Radicale |
| Contacts | Radicale, and Monica for your notes about people |
| Tasks | Vikunja |
| Videos | Jellyfin |
| Live TV | ViniPlay, for the TV guide and recordings |
| Podcasts, Books | Audiobookshelf |
| News | Miniflux |
| Home | Home Assistant |
| Live Usage | Beszel |

adlerOS has a few extras too, which wait in All apps and are there if you want them.
The menu marks their apps as optional and doesn't tick them.

| Extra in adlerOS | Shows what's in |
| --- | --- |
| Web | 4get |
| Code | Gitea |
| Torrents | qBittorrent |
| Sync | Syncthing |
| Recipes | Mealie, which this homelab doesn't install. Run your own and import it in the App Store |
| Mood | Nothing else, and it reads Nomie's entries if you have it |
| Trips | Nothing else, and it shows your flights if you have AirTrail |

The first time you run `install.sh` with adlerOS, the ones in the table are ticked in the menu,
and `--yes` takes them. If you untick some, it says
what you'd be missing and offers them once more. Most of adlerOS's apps still show the
files in `storage/` then, with much less to them. What you chose is kept in
`APPS` in `homelab.env`, and running it again never adds to that by itself. The
list comes from adlerOS (`catalog/built-on.tsv` in its repository), so a new one
there is ticked in the next new homelab. Together they need
[a machine with 8 GB](hardware.md#memory).

## First logins

Every app has its own accounts, on top of Tailscale. Most work the same way:
on your first visit, you create the first account and it becomes the admin.
Do that before you share your tailnet with anyone. The exceptions:

| App | First login |
| --- | --- |
| Vaultwarden | Sign-ups are off. Open `/admin` with `VAULTWARDEN_ADMIN_TOKEN` from its `.env`, invite your email, then register with it. Afterwards, empty the token in `.env` and `docker compose up -d` to close `/admin`. |
| Home screen | `OS_PASSWORD`, in `containers/core/os/.env` (the first run's summary shows it). Change it in Settings → Password; from then on, the changed one counts. |
| Immich, Navidrome | The first account is the admin. `install.sh` offers to make it for you (in a terminal), and with it the login or key adlerOS's Gallery and Music use. |
| Pi-hole | `PIHOLE_PASSWORD` |
| Paperless-ngx | `PAPERLESS_ADMIN_USER` / `PAPERLESS_ADMIN_PASSWORD` |
| File Browser | `admin` / `FILEBROWSER_ADMIN_PASSWORD` (reset to this on every start, so change it in `.env`) |
| Syncthing | `SYNCTHING_GUI_USER` / `SYNCTHING_GUI_PASSWORD` |
| Radicale | `RADICALE_USER` / `RADICALE_PASSWORD` |
| Miniflux | `admin` / `MINIFLUX_ADMIN_PASSWORD` |
| Jellyfin | Its first page is a wizard that makes your account. Add a library on `/media/Movies` and one on `/media/Shows`. |
| ViniPlay | Its first page makes your admin account. Take a password you use nowhere else, since ViniPlay keeps it readable. Then connect it in adlerOS's Live TV and add your playlists and TV guides there, or in its own settings without adlerOS. |
| Home Assistant | Its first page makes your account, then looks for devices at home. |
| Super Productivity sync | `WEBDAV_USERNAME` / `WEBDAV_PASSWORD`, under Settings → Sync → WebDAV |
| Nomie's database | `admin` / `NOMIE_COUCHDB_PASSWORD`, under Settings → Storage → CouchDB |
| Dawarich | Creates an admin `demo@dawarich.app` on first start; its post-start hook replaces the public default password with `DAWARICH_ADMIN_PASSWORD`. Change the email once you're in. |
| BookStack | **Its built-in default: `admin@admin.com` / `password`. Change both right away.** |
| qBittorrent | User `admin` with a temporary password, which `install.sh` prints after the first start. |
| Gitea | Shows an installer on first visit; the defaults are fine. |
| CryptPad | Register the first account, then make it the admin: its public signing key (Settings → Account) into `CRYPTPAD_ADMIN_KEYS` in `.env`, then `./install.sh` again and restart it (`docker compose restart`). To use it in adlerOS's windows rather than a tab, turn on Administration → *Enable remote embedding*: `embed-patch.sh` and its nginx route then let only adlerOS frame it. |
| Matrix | `MATRIX_USER` / `MATRIX_PASSWORD`. Then [link your chat apps](#linking-your-chat-apps). |
| Globnotes | No login by default, because being on your tailnet is the login. Set `GLOBNOTES_AUTH_TYPE=password` in its `.env` to add one. |

Each value lives in that app's `.env`, e.g.
`containers/productivity/paperless-ngx/.env`.

## Linking your chat apps

Matrix keeps your chats on this machine, Element is the page you read them on, and
a bridge for each app links it. Start a chat with the bridge's bot, send it the message below and
do what it answers. Your chats appear by themselves after that.

| App | Bot | Send it | What it wants |
| --- | --- | --- | --- |
| WhatsApp | `@whatsappbot` | `login qr` | A scan from Linked devices on your phone |
| Signal | `@signalbot` | `login qr` | A scan from Linked devices on your phone |
| Discord | `@discordbot` | `login-qr` | A scan in Discord's app |
| Instagram | `@instagrambot` | `login` | Your username and password, or cookies from a browser |
| Telegram | `@telegrambot` | `login qr` | A scan from Devices in its app. First put your own keys from [my.telegram.org](https://my.telegram.org) in `.env` and run `docker compose up -d` |

WhatsApp sends its history once, when you link it. None of these companies offers this for a
personal account, so there's always some chance that one of them logs you out or blocks the
account. The bridges' own [documentation](https://docs.mau.fi/bridges/) has the details.

The images are pinned to a version. When an app changes something and a bridge stops working,
a newer version in `docker-compose.yml` is usually the fix.

---

*powered by logic, coffee, and many sleepless nights*
