# Familie Müßig — Untereisesheim

Website der Familie Müßig aus Untereisesheim, die Perle am Neckar.

## Setup

Statische Single-Page Website, gehostet via GitHub Pages unter [muessig-uhm.de](https://muessig-uhm.de).

## DNS-Konfiguration

Für die Custom Domain folgende DNS-Einträge beim Domain-Provider setzen:

| Typ   | Name | Wert                        |
|-------|------|-----------------------------|
| CNAME | www  | muessig-uhm.github.io      |
| A     | @    | 185.199.108.153             |
| A     | @    | 185.199.109.153             |
| A     | @    | 185.199.110.153             |
| A     | @    | 185.199.111.153             |

Dann in den Repository Settings unter **Pages** die Custom Domain `muessig-uhm.de` eintragen und "Enforce HTTPS" aktivieren.
