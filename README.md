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

## Uruchamianie

Repo zawiera tylko pliki Compose. To nie jest pełna kopia serwera i samo nie wystarczy do odtworzenia wszystkich usług.

- Stosy z `build:` (`downloadeusz`, `normalizeusz`, `uploadeusz`, `prometeusz`, `hapi`) wymagają kodu i `Dockerfile` z osobnych repozytoriów. Pliki Compose trzeba umieścić razem z tym kodem.
- Dane, konfiguracje usług i pliki kont nie są częścią repo.
- Ścieżki `/home/mateusz/...` trzeba dostosować do własnego systemu.
- `bazarr` i `prometeusz` używają portu 6767, więc w tej konfiguracji nie mogą działać jednocześnie.
- `media-stack/jellyfin` i `media-stack/seerr` to osobne warianty usług zdefiniowanych też w `media-stack/compose.yaml`. Nazwy kontenerów i porty się pokrywają, więc należy uruchamiać tylko jeden wariant.
- `reactive-resume` może wymagać dodatkowych zmiennych w `.env`, zgodnie z dokumentacją tego projektu.

Wartości zmiennych należy podać w pliku `.env` obok pliku Compose:

| Zmienna | Stos |
|---|---|
| `SERVER_IP` | `hapi`, `homepage`, `reactive-resume` |
| `BESZEL_AGENT_KEY` | `beszel` (sam klucz razem z typem, np. `ssh-ed25519 ...`) |
| `CLOUDCMD_PASSWORD` | `cloudcmd` |
| `SETTINGS_ENCRYPTION_KEY`, `DUPLICATI_WEBSERVICE_PASSWORD` | `duplicati` |
| `WATCHTOWER_NOTIFICATION_URL` | `watchtower` |
| `SLSKD_WEBHOOK_SECRET` (opcjonalna) | `downloadeusz` |
| `DISCORD_WEBHOOK_URL` (opcjonalna) | `normalizeusz` |

## Bezpieczeństwo

To konfiguracja domowa, nie wzorzec produkcyjny. Przed ponownym użyciem trzeba poprawić co najmniej:

- `cloudcmd` ma włączone logowanie, ale też terminal i konsolę oraz montuje cały system plików hosta z możliwością zapisu. `CLOUDCMD_ROOT` nie należy traktować jako izolacji.
- `watchtower`, `homepage` i `beszel` korzystają z gniazd Dockera lub Podmana. Opcja `:ro` nie ogranicza operacji wykonywanych przez API gniazda.
- `stirling-pdf` ma wyłączone logowanie.
- `duplicati` nasłuchuje na wszystkich interfejsach, przyjmuje dowolne nazwy hosta i może czytać katalog domowy.
- `reactive-resume` zawiera proste przykładowe dane dostępowe, a port SeaweedFS 8333 jest wystawiony poza localhost.
- Większość portów nie jest ograniczona do localhost.
- Wiele obrazów używa tagu `latest`, więc ponowne uruchomienie może pobrać inną wersję.
