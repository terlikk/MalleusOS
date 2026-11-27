<div align="center">

# MalleusOS

**Jeden plik. Jedna komenda. Twój homelab.**

Homelab w jednym pliku: panel w przeglądarce, metryki, kontenery i katalog aplikacji.

[Strona projektu](https://malleus-os.vercel.app) · [Wydania](https://github.com/terlikk/MalleusOS/releases) · [Obraz USB](image/README.md)

`Go` · `Svelte 5` · `Docker` · `SQLite`

</div>

---

## Czym jest MalleusOS?

MalleusOS łączy backend Go i wbudowany panel Svelte w jednym pliku wykonywalnym. Uruchamiasz go jedną komendą na dowolnym sprzęcie z Linuksem, a homelabem zarządzasz z przeglądarki. Repozytorium zawiera również skrypt budowania obrazu USB opartego na Alpine Linux.

**Dwa sposoby uruchomienia:**

| Wariant | Obsługiwane środowisko | Wymagania |
| :--- | :--- | :--- |
| Binarka | Linux amd64 lub arm64, np. mini-PC albo Raspberry Pi z 64-bitowym Linuksem | Działający Docker do zarządzania aplikacjami; dostęp do jego socketu |
| Obraz USB | x86-64, start Legacy BIOS/CSM | Samodzielne zbudowanie obrazu na Linuksie; internet do instalacji dodatkowych pakietów |

Obraz USB nie obsługuje obecnie UEFI ani Raspberry Pi. Wydania CI publikują binarki; nie należy zakładać, że zawierają gotowy obraz USB.

## Funkcje

| Obszar | Co zawiera kod |
| :--- | :--- |
| Monitoring | CPU, RAM, dyski, sieć i dostępne czujniki temperatury; aktualizacje przez SSE i historia do 2 h w API |
| Kontenery | Lista, start, stop, restart, statystyki i logi Dockera |
| Katalog | Szablony m.in. Jellyfin, Nextcloud, Pi-hole, Samba, Uptime Kuma, Kiwix i serwerów gier |
| Własne aplikacje | Szablony YAML oraz budowanie projektów z repozytorium Git lub ZIP zawierającego Dockerfile |
| Dane | Pobieranie archiwów tar.gz z wolumenów aplikacji katalogowych |
| Aktualizacje | Pobieranie obrazów aplikacji i nowej binarki MalleusOS z GitHuba |
| Sieć lokalna | Reverse proxy na porcie 80 i mDNS dla adresów `.malleus.local` |
| Wyświetlanie | Panel przeglądarkowy oraz widok kiosku pod `/kiosk` |

Dostępność aplikacji zależy od architektury ich obrazów Docker, wymaganych portów i konfiguracji konkretnego urządzenia.

## Szybki start — jedna komenda

Potrzebujesz Linuksa amd64/arm64, `curl` i działającego Dockera. Dla wdrożeń z repozytorium potrzebny jest również Git. Wybierz binarkę zgodną z architekturą hosta.

```sh
# Linux amd64; na Linux arm64 zamień amd64 na arm64.
curl -fLo malleus https://github.com/terlikk/MalleusOS/releases/latest/download/malleus-linux-amd64 \
  && chmod +x malleus && sudo ./malleus
```

Otwórz `http://ADRES-URZĄDZENIA:8443` i ustaw hasło. Domyślne uruchomienie korzysta z HTTP, mimo numeru portu 8443. Uprawnienia muszą pozwalać na dostęp do Dockera, zapis danych i — jeśli używasz proxy — nasłuch na porcie 80.

Panel jest wbudowany w binarkę. Pobieranie obrazów, aktualizacji i treści z internetu wymaga połączenia z siecią; same lokalne metryki i panel nie wymagają zewnętrznej usługi.

## Konfiguracja

| Flaga | Domyślnie | Znaczenie |
| :--- | :--- | :--- |
| `-addr` | `:8443` | Adres nasłuchu panelu i API |
| `-data` | `data` | Zapisywalny katalog SQLite i szablonów |
| `-docker-sock` | `/var/run/docker.sock` | Socket działającego Dockera |
| `-interval` | `1s` | Interwał zbierania metryk |
| `-proxy` | `:80` | Reverse proxy; `-proxy ""` wyłącza je |
| `-mdns` | `true` | Rozgłaszanie nazw lokalnych |
| `-tls` | `false` | HTTPS z certyfikatem samopodpisanym |

Nazwy `.malleus.local` zależą od obsługi mDNS w sieci i na urządzeniu klienta. Gdy nie działają, użyj adresu IP. Flaga `-tls` dotyczy panelu/API; nie zmienia automatycznie proxy na porcie 80 w proxy HTTPS.

## Aktualne ograniczenia

- **Logowanie zależy od SQLite.** Jeśli otwarcie bazy się nie powiedzie, obecny kod uruchamia historię w pamięci i wyłącza uwierzytelnianie. Sprawdź zapisywalność katalogu danych i komunikaty przy starcie; nie wystawiaj tak uruchomionego panelu do internetu.
- **Kopie są eksportem wolumenów.** Nie obejmują automatycznego przywracania ani gwarancji spójności danych aktywnej bazy. Zatrzymaj zapis lub użyj mechanizmu backupu danej aplikacji.
- **Aktualizacja binarki wymaga testów na docelowym hoście.** Mechanizm pobiera plik z najnowszego wydania i podmienia program; kod nie weryfikuje podpisu ani sumy kontrolnej pobranego pliku.
- **Obraz USB jest wariantem rozwojowym.** Ma stały rozmiar 1,5 GiB, startuje w Legacy/CSM, a Docker i Git są doinstalowywane przy starcie, gdy ich brakuje. Szczegóły: [dokumentacja obrazu](image/README.md).
- **Stan danych wymaga ochrony.** System działający w RAM nie chroni zapisywanej partycji danych przed skutkami utraty zasilania.

## Rozwój

Go ≥ 1.24, Node.js ≥ 20 oraz npm. Linux jest docelowym systemem działania metryk i integracji z Dockerem.

```sh
git clone https://github.com/terlikk/MalleusOS.git
cd MalleusOS
make web
make build
./bin/malleus -proxy "" -mdns=false
```

| Polecenie | Wynik |
| :--- | :--- |
| `make web` | Budowa panelu do `web/dist` |
| `make build` | Binarka lokalna w `bin/malleus` |
| `make build-all` | Binarki Linux amd64 i arm64 |
| `make vet` | Statyczna analiza Go |
| `make run` | Budowa backendu i start; panel wymaga wcześniejszego `make web` |
| `make image` | Budowa obrazu USB; wymaga przygotowanych binarek i narzędzi systemowych |

Dla pracy nad frontendem: `cd web && npm run dev`. Vite przekazuje zapytania `/api` do backendu. Do pracy bez prawdziwego Dockera służy `go run ./tools/fakedocker`, a backend uruchamia się z `-docker-sock /tmp/fakedocker.sock`.

<details>
<summary><strong>Struktura i API</strong></summary>

- `agent/` — metryki z Linuksa.
- `server/` — HTTP API, SSE, logowanie, katalog i wdrożenia.
- `docker/` — klient Docker Engine.
- `storage/` — SQLite: historia, sesje i projekty.
- `web/` — panel Svelte wbudowany w binarkę.
- `catalog/` — definicje aplikacji.
- `image/` — skrypt obrazu Alpine Linux.
- `site/` — statyczna strona projektu.

`GET /api/v1/health` jest publicznym endpointem diagnostycznym. Metryki, historia, strumienie oraz zarządzanie aplikacjami wymagają sesji, gdy uwierzytelnianie jest aktywne.

CI buduje panel i obie binarki oraz uruchamia `go vet`. Workflow wydania uruchamia się dla tagów `v*` lub ręcznie z zakładki Actions.

</details>

## License

[AGPL-3.0](LICENSE).
