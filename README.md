# home-lab

Archiwum konfiguracji Docker Compose mojego domowego serwera **Serweusz**. Home lab nie jest już używany.

> **English:** Docker Compose files from my retired home server (Debian 13). Published as an archive; the stacks have not been tested from this repository.

## Sprzęt i system

- Lenovo ThinkCentre E73 SFF, Intel i5-4590S, 8 GB RAM, SSD 250 GB
- Debian 13 (trixie), Docker; jeden agent Beszel monitorował też Podmana

## Usługi

| Folder w `docker/` | Zawartość | Porty hosta |
|---|---|---|
| `media-stack` | Jellyfin, Seerr, qBittorrent, Sonarr, Radarr, Prowlarr, Bazarr | 8096, 5055, 8080, 6881, 8989, 7878, 9696, 6767 |
| `navidrome` | Navidrome, serwer muzyki | 4533 |
| `slskd` | slskd, klient sieci Soulseek | 5030, 50300 |
| `downloadeusz` | własna aplikacja | 9000 |
| `normalizeusz` | własna aplikacja | brak |
| `uploadeusz` | własna aplikacja | 8800 |
| `prometeusz` | własna aplikacja, webowy panel dla Antigravity CLI | 6767 |
| `hapi` | HAPI Hub, [mój fork](https://github.com/matiziompl/hapi-fork) projektu tiann/hapi | 3006 |
| `homepage` | Homepage, panel startowy | 3000 |
| `beszel` | Beszel i dwa agenty monitorujące | 8090 |
| `duplicati` | Duplicati, kopie zapasowe | 8200 |
| `cloudcmd` | Cloud Commander, menedżer plików w przeglądarce | 8000 |
| `stirling-pdf` | Stirling PDF | 8085 |
| `reactive-resume` | Reactive Resume z PostgreSQL, Redis i SeaweedFS | 3050, 8333, 5432 (tylko localhost) |
| `watchtower` | Watchtower, aktualizacje kontenerów | brak |
