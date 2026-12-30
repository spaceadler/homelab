# Hardware

← [README](../README.md)

The reference machine is a Raspberry Pi 4 Model B (8 GB). It's chosen for
its balance of power draw and I/O, though any 64-bit x86 machine works just
as well.

| Component | Specification | Purpose & Justification |
| --- | --- | --- |
| **Compute Node** | Raspberry Pi 4 Model B | The **8GB RAM** variant handles the memory-hungry apps (Immich's machine learning especially). |
| **Primary Storage** | 1TB SSD (SATA via USB 3.0) | Holds the OS, the apps and every file. Replaces the MicroSD card to avoid corruption. |
| **Boot Media** | USB MSD | Boots straight from the SSD (EEPROM `BOOT_ORDER=0xf41`), bypassing the SD card. |
| **Power** | USB-C Supply | A stable 5.1V/3A supply prevents SSD brownouts. |
| **Network** | Gigabit Ethernet | Wired to the router for streaming and large transfers. |

## Memory

The twelve apps [adlerOS sits on](apps.md#the-ones-adleros-sits-on), with the core
apps and adlerOS, hold **about 5 GB** when nobody is using them. That was measured
on a Raspberry Pi 4 with 8 GB in December 2026, counting what each app's containers
had in memory and in swap:

| App | In memory and swap |
| --- | --- |
| Immich | 1.5 GB |
| Dawarich | 1.1 GB |
| Paperless-ngx | 0.9 GB |
| Home Assistant | 0.4 GB |
| Jellyfin | 0.3 GB |
| Monica | 0.2 GB |
| Audiobookshelf, Beszel, Miniflux, Navidrome, Radicale and Vikunja | 0.4 GB together |
| Core apps and adlerOS | 0.6 GB together |

That Pi ran other apps as well, so about 3.5 GB of it had been moved to swap. In
use they want more. [Immich](https://docs.immich.app/install/requirements) asks for
a machine with at least 6 GB for itself and recommends 8, mostly for the hours
after you upload many photos at once.

So all of them fit on an 8 GB Pi with swap set up, and leave little room for more.
With 4 GB, untick Immich, Dawarich and Paperless-ngx first. Gallery and Documents
in adlerOS then show the files in your storage.

The Pi-specific preparation (USB boot, zram and swap) is in the
[How-to-Use Guide](../how-to-use.md#1-prepare-the-machine).

---

*powered by logic, coffee, and many sleepless nights*
