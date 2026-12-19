# Betrieb von talamund-1 (Kurzfassung)

Alles nur mit eingeschaltetem Tailscale erreichbar.

| Was | Adresse |
|---|---|
| ERPNext | https://talamund-1.tailc422f1.ts.net |
| Raven (Aufträge) | https://talamund-1.tailc422f1.ts.net/raven, Kanal „auftraege“ |
| Paperclip (Board) | https://talamund-1.tailc422f1.ts.net:8443 |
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

## Nicht anfassen
- Paperclip-Geheimnis „Claude API Kennzeichen“ (Platzhalter, sonst läuft der API-Agent übers Abo).
- ERPNext-Benutzer „KI Brücke“ nicht öffnen und speichern (Raven schaltet ihn sonst ab; Behebung in /opt/talamund/bruecke/LIESMICH.md).
- Agent „General“ bleibt pausiert.

## Regelmäßig
- **Täglich 03:30**: Backup läuft automatisch (restic → IONOS Object Storage).
- **Monatlich**: agy von Hand aktualisieren (Selbstaktualisierung ist aus), Anleitung in der Betriebsnotiz auf dem Server. Kosten in Paperclip und Claude Console ansehen.
- **01.12.2027**: Claude-API-Schlüssel erneuern (läuft 31.12.2027 ab), neuen Schlüssel in `/etc/ki/anthropic.env` eintragen, nicht in Paperclip.
- Nach ERPNext-Updates die Rechte der KI-Benutzer prüfen (`/opt/frappe/talamund/ki-rollen.py`).

## Wo was liegt
- Routing-Regeln: `routing/regeln.yaml` (Repo) = `/opt/talamund/routing/regeln.yaml`; Protokoll `/var/log/talamund/routing.jsonl`
- Brücke: `/opt/talamund/bruecke`, Protokoll `/var/log/talamund/bruecke.jsonl`
- Backup-Skript: `betrieb/talamund-backup` (Repo) = `/usr/local/sbin/talamund-backup`
- Wiederherstellung: `docs/betrieb/wiederherstellung.md`
- Stand und Entscheidungen: `STATUS.md`
