# ISW-Fernwartung-Server

Quelltext des Vermittlungsservers, über den die [ISW-Fernwartung](https://github.com/ITServiceWalter/ISW-Fernwartung) von [IT-Service Walter](https://it-service-walter.com/) läuft. Kunden brauchen dieses Projekt nicht, für die Fernwartung genügt das Programm.

## Grundlage

[rustdesk-server](https://github.com/rustdesk/rustdesk-server), Stand 691a45e (Kennung 1.1.17). Unsere Fassung heißt 1.1.17-isw1.

## Was wir geändert haben

Der Server löscht die Daten von Geräten, die sich eine einstellbare Zahl von Tagen nicht gemeldet haben. Auf Wunsch schreibt er ein Verbindungsprotokoll mit eigener Aufbewahrungsfrist und lässt Fernwartungen nur von festgelegten Adressen aus zu. Eingestellt wird das in der Datei isw-server.json. Der größte Teil steht in src/isw.rs.

## Quelltext und Lizenz

Der vollständige Quelltext liegt als ZIP bei der [Veröffentlichung](https://github.com/ITServiceWalter/ISW-Fernwartung-Server/releases), unsere Änderungen zusätzlich als Patch. Es gilt die AGPL-3.0.

IT-Service Walter ist mit den Herstellern von RustDesk nicht verbunden.
