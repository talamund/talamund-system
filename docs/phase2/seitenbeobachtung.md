# Phase 2, Schritt 5: Seitenbeobachtung (changedetection.io)

Stand: 20.12.2026

- Adresse (nur Tailnet): https://talamund-1.tailc422f1.ts.net:7443
- changedetection.io 0.71.4 als Docker-Container, nur 127.0.0.1 + tailscale serve, RAM-Grenze 512 MB.
- Daten: `/srv/talamund/changedetection` (im nächtlichen Backup). Konfiguration: `/opt/talamund/changedetection/`.
- Update-Abfrage beim Hersteller aus; Container ohne Zugangsdaten, keine internen Adressen abrufbar.
- Meldungen gehen in den Raven-Kanal „auftraege“ (mit Vorher/Jetzt). Zusätzlich Meldung, wenn eine Seite > 30 h nicht abrufbar ist oder der Dienst > 1 h ausfällt (nur in Nachbildung getestet).
- Angepasst: `takt.sh`. Alte Fassung: `/opt/talamund/vorlagen/backup-schritt5-20261220/`; Rückweg: `/opt/talamund/bruecke/LIESMICH.md`.

## Beobachtete Seiten (1x täglich)
- KDP-Hilfe „Buch erstellen“ (Titel-Limits)
- KDP-Hilfe „Taschenbuchtantiemen“

## Regeln
- Keine Amazon-Shopseiten beobachten.
- Seiten, die Inhalt nur per JavaScript laden, werden nicht unterstützt.
- Oberfläche hat kein Passwort (nur Tailnet). Passwort optional unter „Settings“.

## Test 20.12.2026
Eigene Testseite geändert → Meldung nach gut 1 Minute in Raven. Testseite entfernt. Kosten 0 €.
