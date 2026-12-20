# Phase 2, Schritt 2: Gegenprüfung und Geister-Browser

Stand: 20.12.2026

## Ablauf
1. Eine Recherche-Aufgabe (Label `recherche`, meist Gemini) wird fertig.
2. Der Verteiler legt automatisch eine Unteraufgabe „Gegenprüfung TAL-…“ an (Label `pruefen`, Codex Abo; Ersatz Claude Abo).
3. Das prüfende Modell öffnet jede Quelle, vergleicht jede Zahl mit dem Seitentext, ersetzt tote Links durch erreichbare (möglichst Primär-)Quellen und vergibt erst dann [F]. Nicht bestätigte Aussagen werden [U].
4. Die korrigierte Fassung und das Prüfprotokoll kommen als Kommentar an die Aufgabe.
5. Die Brücke schickt den KI-Entwurf erst nach der Prüfung an ERPNext. Hängt die Prüfung, kommt er mit dem Hinweis „nicht gegengeprüft“.

Gemini bekommt weiterhin keinen Zugriff auf Webseiten (nur Suche).

## Geister-Browser
- Dienst `talamund-leser` auf talamund-1 mit eigenem Chromium (Playwright), nur lesen: kein Login, keine Downloads, keine Formulare.
- Für Seiten, die JavaScript brauchen. Manche Seiten bleiben leer (z. B. KDP-Community). Dann sucht das prüfende Modell eine Ersatzquelle.

## Dateien auf dem Server
- Prüf-Anweisung: `/opt/talamund/vorlagen/gegenpruefung.md`
- Angepasst: Verteiler, Brücke, Startskripte für Codex, Gemini und Claude (Abo)
- Alte Fassungen: `/opt/talamund/vorlagen/backup-schritt2-20261220/`
- Rückweg: `/opt/talamund/bruecke/LIESMICH.md`

## Test vom 20.12.2026
| Prüfung | Geprüft | Ergebnis |
|---|---|---|
| TAL-21 | TAL-16 KDP-Limit | 2 Titel/Format/Woche bestätigt, 1 toter Link ersetzt |
| TAL-20 | TAL-17 Buchmarkt 2025 | 9,62 Mrd. €, −2,7 % bestätigt, 1 toter Link ersetzt |
| TAL-19 | TAL-18 Lektorat | 3 Angaben korrigiert (4–7 € statt 4,50–7,50 €), 2 tote Links ersetzt; 5–8 €/8–15 € sind Werte eines einzelnen Anbieters |
| ohne Nr. | TAL-17 mit falscher Zahl 9,26 | erkannt und auf 9,62 berichtigt |

Alle 22 Links in den Quellenlisten erreichbar und geöffnet. Der Geister-Browser hat eine JavaScript-Testseite gelesen.
Kosten: 0 € zusätzlich (Codex-Abo-Kontingent, gut 2 Min. je Prüfung). Claude (API) nicht genutzt.

## Offen
- Echter Durchlauf aus ERPNext/Raven bis zum KI-Entwurf (bisher nur trocken getestet).
