# Abnahmeliste Phase 2: Recherche und Markt

Stand: 20.12.2026, 21:45 Uhr

| # | Punkt aus dem Plan | Ergebnis | Nachweis |
|---|---|---|---|
| 1 | Jede Recherche hat Kurzantwort, Belege und Quellen mit Link und Datum | erfüllt | TAL-16–18, KI-00006–KI-00010 |
| 2 | Ein zweites Modell prüft jedes Ergebnis und findet eine absichtlich falsche Zahl | erfüllt | Codex hat 9,26 auf 9,62 Mrd. € berichtigt; TAL-19–21 |
| 3 | Der Geister-Browser hat eine JavaScript-Seite gelesen | erfüllt | Dienst `talamund-leser`, Testseite vollständig gelesen |
| 4 | Freigegebene Ergebnisse liegen als Markdown mit festem Kopf vor und werden für Folgefragen genutzt | erfüllt | KI-00006 freigegeben 18:08, abgelegt 18:09; von KI-00007 und KI-00008 als Quelle genutzt |
| 5 | Ein großer Auftrag aus Raven läuft ohne Handarbeit bis zum Bericht | erfüllt | `#tief` in Raven → TAL-22–34 → KI-00006 (32 Min.) |
| 6 | Die Seitenbeobachtung meldet Änderungen in Raven | erfüllt | Testseite geändert → Meldung nach gut 1 Min. |
| 7 | Vier Marktrecherchen sind geprüft, das Entscheidungspapier liegt vor | erfüllt | KI-00007–KI-00010; https://claude.ai/artifact/4LUWEa8ur9oqqZoubEkWA3 |
| 8 | Keine neuen Kosten, API-Limits unverändert | erfüllt | Alles über Abos; Claude (API) unverändert bei 0,15 $ |
| 9 | Anleitungen im Repo | erfüllt | docs/phase2/ (Vorlage, Gegenprüfung, Wissensordner, tiefe Recherche, Seitenbeobachtung) |

## Noch nicht an echten Fällen gesehen
- Neue Fassung von `tief.py` (vollständige Quellen, weniger Fehlalarme): wirkt ab der nächsten tiefen Recherche.
- Verteiler setzt das Label `recherche` bei Erkennung über Stichwörter: nur in der Nachbildung getestet.
- Meldung bei Ausfall der Seitenbeobachtung: nur in der Nachbildung getestet.

## Nicht umgesetzt (optional)
- Apify: Ausgabenlimit 5 $ und API-Schlüssel legt Karsten selbst an, wenn eine Spezialabfrage nötig wird.

## Offene Hinweise
- Die Oberfläche der Seitenbeobachtung (:7443) hat noch kein Passwort (nur im Tailnet erreichbar).
- Frappe-Update 16.66.0 → 16.67.1: nicht in ERPNext klicken; Update geplant mit neuem Image und Backup.
