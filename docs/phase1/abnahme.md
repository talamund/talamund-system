# Abnahme Phase 1 (Stand 19.12.2026)

| # | Punkt aus dem Plan | Stand | Nachweis |
|---|---|---|---|
| 1 | Server nur über Tailscale, kein offener Port | erfüllt | ufw nur tailscale0 + 41641/udp, IONOS-Port-22-Regel gelöscht |
| 2 | Tägliche Sicherung außer Haus, Wiederherstellung auf frischem Server getestet | erfüllt | restic täglich 03:30; Test 19.12. auf talamund-test, 27 Min |
| 3 | ERPNext 16 deutsch mit erpnext_germany, eu_einvoice, Raven | erfüllt | Schritt 4 |
| 4 | KI-Benutzer: Entwürfe ja, buchen/löschen nein | erfüllt | 69 Rechte-Tests (Schritt 5), KI Brücke geprüft (Schritt 9) |
| 5 | Paperclip am Handy, Anmeldung, Telemetrie aus | erfüllt | Schritt 6 |
| 6 | Jeder Agent hat eine Testaufgabe erledigt | erfüllt, mit Abweichung | 4 KI-Agenten statt 6: TAL-1 Codex, TAL-2 Gemini, TAL-3 Claude (Abo), TAL-4 Claude (API). Keine Gemini- und OpenAI-API (Entscheidung 18.12.) |
| 7 | Abo-Kontingent leer → Ausweichweg mit Begründung | erfüllt im simulierten Test | Verteiler: Claude (Abo) → Claude (API), Gemini → Claude → Codex, Codex → Credits → Claude. Ein echt leeres Kontingent kam noch nicht vor |
| 8 | Anweisung vom Handy bis zum Entwurf ohne Handarbeit | erfüllt | Handy-Test TAL-14 → KI-00004, von Karsten freigegeben |
| 9 | API-Grenzen eingestellt, zusammen höchstens 50 € | erfüllt, mit Abweichung | Anthropic 20 $/Monat; OpenAI: keine API, 15 € Credits ohne Auto-Aufladen; Gemini: keine API; Paperclip 50 $ hart |
| 10 | Anleitung für Betrieb und Wiederherstellung im Repo | erfüllt | docs/betrieb/betrieb.md, docs/betrieb/wiederherstellung.md |

## Zusätzlich erledigt
- Gemini-Websuche mit festen Sperren (Shell, Downloads, Browser, Erweiterungen), agy-Updates von Hand.
- Routing-Regeln mit Begründung als Kommentar und Protokoll.

## Offen, nicht Teil der Abnahme
- Backup-Lauf vom 20.12. mit den ergänzten Ordnern prüfen.
- `--group-by host,tags` beim Aufräumen alter Backups (wartet auf Karstens Ja).
- Region und Repo-Adresse des Backups im Passwort-Manager nachtragen (Karsten).
- Für Phase 4 notiert: Meldung bei fehlgeschlagenem Backup, zweite Backup-Kopie an anderem Ort, eigener IONOS-Benutzer nur für den Backup-Bucket, Mailversand aus ERPNext, Steuerbüro bestätigt §19 und SKR04.
