# Obraz USB MalleusOS

**Rozwojowy obraz Alpine Linux dla komputerów x86-64 z Legacy BIOS/CSM.**

[Powrót do projektu](../README.md) · [Skrypt budowania](build.sh)

## Zakres wsparcia

| Element | Obecny stan |
| :--- | :--- |
| Architektura | x86-64 / amd64 |
| Rozruch | Legacy BIOS/CSM; brak konfiguracji UEFI |
| Podstawa | Alpine Linux 3.21.3 w trybie diskless |
| Rozmiar | 1536 MiB; partycja rozruchowa 900 MiB, reszta na dane |
| Sieć | DHCP na `eth0`; inne nazwy interfejsów mogą wymagać dostosowania |
| Dystrybucja | Obraz budowany lokalnie; workflow release publikuje binarki |

Nie jest to obraz dla Raspberry Pi. Dla ARM64 użyj binarki MalleusOS na istniejącym 64-bitowym Linuksie.

## Jak przechowywane są dane

- Partycja FAT32 `MALLEUS` zawiera pliki rozruchowe Alpine i konfigurację `malleus.apkovl.tar.gz`.
- System działa w RAM.
- Partycja ext4 `malleus-data` jest montowana pod `/var/lib/malleus` i przechowuje bazę oraz dane Dockera.

**Pendrive pozostaje nośnikiem danych podczas pracy.** Nie wyjmuj go z działającego serwera. Tryb RAM nie gwarantuje odporności SQLite i wolumenów na utratę zasilania; przed odłączeniem nośnika zamknij system.

Skrypt startowy instaluje Docker i Git z repozytoriów Alpine, gdy nie znajduje Dockera. Ponieważ pakiety są instalowane w systemie działającym w RAM, sam skrypt nie gwarantuje ich zachowania po restarcie. Nie zakładaj, że internet będzie potrzebny tylko raz.

## Budowa

Wymagany jest Linux z dostępem do urządzeń loop i montowania systemów plików, uprawnienia root oraz narzędzia: `wget`, `sfdisk`, `losetup`, `mkfs.vfat`, `mkfs.ext4`, `syslinux`, `tar`, `gzip`, `truncate`, `mount`, `umount` i `dd`. Skrypt oczekuje także pliku `mbr.bin` z pakietu syslinux. Kontener lub WSL2 wymagają osobnego sprawdzenia tych możliwości.

Z katalogu głównego repozytorium:

```sh
make web
make build-all
sudo sh image/build.sh
```

Wynik: `image/malleusos-amd64.img`. Skrypt pobiera ISO Alpine, tworzy partycje i dodaje wcześniej zbudowaną binarkę. Używa katalogów roboczych `/mnt/malleus-*`; wykonuj budowę w przygotowanym środowisku.

## Wgranie na pendrive

Sprawdź identyfikator urządzenia w `lsblk` i odmontuj jego partycje przed zapisem. Poniższe polecenie **nadpisuje cały wybrany nośnik**. `/dev/sdX` jest miejscem na właściwy identyfikator, a nie wartością do użycia bez zmian.

```sh
lsblk
sudo dd if=image/malleusos-amd64.img of=/dev/sdX bs=4M status=progress conv=fsync
```

Wybierz rozruch USB w trybie Legacy/CSM. Po uruchomieniu sprawdź adres przydzielony przez DHCP i otwórz `http://ADRES-SERWERA:8443`. Adres `http://malleus.local` zależy dodatkowo od poprawnego działania proxy i mDNS. Ustaw hasło oraz sprawdź logi uruchomienia.

## Test w maszynie wirtualnej

```sh
qemu-system-x86_64 -m 2048 \
  -drive format=raw,file=image/malleusos-amd64.img \
  -nic user,hostfwd=tcp::8443-:8443
```

Jeżeli system wystartuje i otrzyma sieć, panel będzie dostępny na hoście pod `http://localhost:8443`. Test w QEMU nie zastępuje sprawdzenia rozruchu, sieci i trwałości danych na docelowym sprzęcie.

## Przed regularnym używaniem

Sprawdź restart, dostępność Dockera, zachowanie danych aplikacji i możliwość odtworzenia kopii. Obraz ma stały rozmiar; dodatkowa pojemność pendrive’a nie jest automatycznie dodawana do partycji danych.
