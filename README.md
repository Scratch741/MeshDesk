# MeshDesk

Neoficiální aplikace pro síť [MeshCore](https://meshcore.co.uk/). Tento repozitář obsahuje jen hotové programy ke stažení,
aplikace si odsud samy zjišťují nové verze.

## Co chcete?

| Chci… | Aktuální verze | Stáhnout | Starší verze |
|---|---|---|---|
| **MeshDesk pro Android**: zprávy, kontakty, mapa, správa repeaterů; připojení ke companionu přes USB, Bluetooth, Wi‑Fi nebo k meshcore-serveru | 1.0.24 | [MeshDesk-1.0.24.apk](https://github.com/Scratch741/MeshDesk/releases/download/android-1.0.24/MeshDesk-1.0.24.apk) | [všechny](https://github.com/Scratch741/MeshDesk/releases?q=android) |
| **MeshDesk pro Windows**: klient k meshcore-serveru nebo přímo ke companionu (Wi‑Fi, USB, Bluetooth); zprávy, sledování zařízení, mapa, doručení zpráv | 1.13.10 | [MeshDesk.exe](https://github.com/Scratch741/MeshDesk/releases/download/windows-1.13.10/MeshDesk.exe) | [všechny](https://github.com/Scratch741/MeshDesk/releases?q=windows) |
| **MeshCore Server**: Windows aplikace, která spouští a hlídá meshcore-server, webového klienta a jejich služby | 1.3.1 | [MeshCoreServer.exe](https://github.com/Scratch741/MeshDesk/releases/download/server-1.3.1/MeshCoreServer.exe) | [všechny](https://github.com/Scratch741/MeshDesk/releases?q=server) |
| **meshcore-server** (Python): samotný server, který drží spojení s companionem | — | [Scratch741/meshcore-server](https://github.com/Scratch741/meshcore-server) | — |

MeshDesk pro Windows a MeshCore Server potřebují upravený [meshcore-server](https://github.com/Scratch741/meshcore-server)
(fork projektu [pmalecek/meshcore-server](https://github.com/pmalecek/meshcore-server), licence MIT). Android se umí připojit
přímo ke companionu i bez serveru.

## Aktualizace

Aplikace si nové verze najdou samy (Android na kartě Více, Windows v Nastavení → Aktualizace) a nainstalují je až po potvrzení.
Každé vydání má v popisu otisk SHA-256, aplikace ho před instalací ověří. Aktualizace pro Android jsou podepsané stejným klíčem,
Android jinak podepsaný soubor jako aktualizaci nepřijme.

Vydání se značí podle aplikace: `android-1.0.24`, `windows-1.13.10`, `server-1.3.1`. Štítek „Latest“ na GitHubu patří MeshDesku pro Windows,
ostatní najdete v tabulce výše.
