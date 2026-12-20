# Betrieb von talamund-1 (Kurzfassung)

Alles nur mit eingeschaltetem Tailscale erreichbar.

| Was | Adresse |
|---|---|
| ERPNext | https://talamund-1.tailc422f1.ts.net |
| Raven (Aufträge) | https://talamund-1.tailc422f1.ts.net/raven, Kanal „auftraege“ |
| Paperclip (Board) | https://talamund-1.tailc422f1.ts.net:8443 |
| Seafile (Dateien) | https://talamund-1.tailc422f1.ts.net:9443, Benutzer karsten@talamund.local |
| Server-Zugang | `ssh admin@talamund-1` (Notzugang: IONOS-Konsole, Benutzer admin) |

## Aufträge geben
- **Raven**: neue Nachricht im Kanal „auftraege“. Hashtag bestimmt den Agenten: `#recherche` → Gemini, `#code`/`#pruefen` → Codex, `#text` → Claude. Ohne Hashtag entscheiden Stichwörter, sonst Claude (Abo).
- **ERPNext**: ToDo dem Benutzer „KI Brücke“ zuweisen.
- **Paperclip direkt**: Aufgabe mit Status „Todo“ ohne Zuständigen anlegen (Verteiler weist zu) oder selbst einem Agenten zuweisen (bleibt dort). „Backlog“ = Parkplatz.
- Rechercheaufträge gehen als Suchbegriffe an Google: keine vertraulichen Daten hineinschreiben.

## Ergebnisse freigeben
Nach etwa 2 Minuten plus Laufzeit kommt in Raven der Link zum **KI Entwurf**. Status auf „Freigegeben“ oder „Abgelehnt“ setzen. Nur Karsten kann freigeben.
Steht an einer Aufgabe „Alle Wege leer, bitte entscheiden“: Aufgabe selbst zuweisen oder wieder auf „Todo“ stellen.

## Kosten und Grenzen
- Abo-Agenten: Claude (Abo), Codex (Abo), Gemini (Abo) ohne Zusatzkosten. Codex nutzt bei leerem Limit die ChatGPT-Credits (Paperclip zählt das nicht).
- Claude (API): Ausweichweg, Sonnet 5.5, 20 $/Monat harter Stopp, ~2 $ pro Lauf, Limit zusätzlich in der Claude Console.
- Paperclip-Firmenbudget 50 $/Monat. Regel „Preis unbekannt = erlauben“ **nicht ändern** (Verteiler-Läufe zählen dort hinein).
- Keine Gemini-API, keine OpenAI-API (Entscheidungen 18.12.2026).

## Seafile (Dateien, OneDrive-Ersatz)
- Seafile Pro 14.0.12 (kostenlos bis 3 Nutzer) in `/opt/seafile` (`docker compose` dort), eigene MariaDB + Redis, nur 127.0.0.1:8090, per `tailscale serve` auf Port 9443.
- Dateien liegen in den IONOS-Buckets `talamund-seafile-commit-1508`, `-fs-1508`, `-block-1508` (eu-central-3). Zugriff nur mit dem IONOS-Benutzer „seafile“ (Bucket-Policy); dessen Schlüssel steht nur in `/opt/seafile/.env` und im Passwort-Manager. Er kommt nicht an den Backup-Bucket.
- Schlüssel erneuern: `ssh -t admin@talamund-1 sudo /opt/seafile/schluessel-eintragen.sh` (prüft danach selbst den Zugriff).
- Versionen und Papierkorb 60 Tage, Kontingent 300 GB je Benutzer (`/opt/seafile-data/seafile/conf/seafile.conf`). Bereinigung `seafile-gc.timer` am 1. des Monats 04:30.
- RAM-Grenzen: Seafile 2 GB / 2 CPU, Datenbank 1 GB, Redis 256 MB.
- Backup: Datenbank-Abzug nach `/var/backups/seafile` im nächtlichen Backup. Die Datei-Blöcke liegen nur in den Buckets (zweite Kopie ist für Phase 4 vorgemerkt).
- Kosten: ca. 0,83 € brutto je 100 GB und Monat.
- Updates: Image-Tag in `/opt/seafile/.env` von Hand erhöhen, nur nach einem Backup.

## Nicht anfassen
- Paperclip-Geheimnis „Claude API Kennzeichen“ (Platzhalter, sonst läuft der API-Agent übers Abo).
- ERPNext-Benutzer „KI Brücke“ nicht öffnen und speichern (Raven schaltet ihn sonst ab; Behebung in /opt/talamund/bruecke/LIESMICH.md).
- Agent „General“ bleibt pausiert.

## Regelmäßig
- **Täglich 03:30**: Backup läuft automatisch (restic → IONOS Object Storage).
- **Monatlich**: Seafile-Version prüfen, agy von Hand aktualisieren (Selbstaktualisierung ist aus), Anleitung in der Betriebsnotiz auf dem Server. Kosten in Paperclip und Claude Console ansehen.
- **01.12.2027**: Claude-API-Schlüssel erneuern (läuft 31.12.2027 ab), neuen Schlüssel in `/etc/ki/anthropic.env` eintragen, nicht in Paperclip.
- Nach ERPNext-Updates die Rechte der KI-Benutzer prüfen (`/opt/frappe/talamund/ki-rollen.py`).

## Wo was liegt
- Routing-Regeln: `routing/regeln.yaml` (Repo) = `/opt/talamund/routing/regeln.yaml`; Protokoll `/var/log/talamund/routing.jsonl`
- Brücke: `/opt/talamund/bruecke`, Protokoll `/var/log/talamund/bruecke.jsonl`
- Backup-Skript: `betrieb/talamund-backup` (Repo) = `/usr/local/sbin/talamund-backup`
- Wiederherstellung: `docs/betrieb/wiederherstellung.md`
- Stand und Entscheidungen: `STATUS.md`
