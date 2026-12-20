# Phase 2, Schritt 3: Wissensordner

Stand: 20.12.2026

## Ort und Rechte
- `/srv/talamund/wissen/` auf talamund-1, gehört dem Benutzer `agenten` (Ablage schreibt). KI-Programme (`ki`) dürfen nur lesen.
- Liegt im nächtlichen Backup (`/srv/talamund`), das Archiv mit alten Fassungen auch.

## So kommt etwas hinein
1. Karsten setzt in ERPNext einen „KI Entwurf“ aus einer Recherche auf „Freigegeben“.
2. Nach etwa 2 Minuten legt `/opt/talamund/wissen/wissen.py` ihn als Markdown-Datei ab. Nur Recherchen, keine Texte.
3. Wird ein freigegebener Entwurf geändert, entsteht eine neue Version. Wird die Freigabe zurückgenommen, verschwindet die Datei; alte Fassungen bleiben im Archiv.
4. `INDEX.md` wird automatisch gepflegt (damit auch Gemini Einträge findet).

## Fester Kopf
Titel, Quelle, Status, Vertraulichkeit (automatisch „intern“), Version, Datum, Kennung.

Achtung: Alle Agenten lesen den Ordner, Inhalte können an Google, OpenAI und Anthropic gehen. Nichts Vertrauliches freigeben.

## Nur-Lesen für Claude (Abo)
Bei Aufgaben mit Label `recherche` oder `pruefen` (oder wenn das Label nicht abfragbar ist) kann Claude (Abo) nur lesen und suchen, keine Befehle, keine Dateien schreiben (`/opt/talamund/ki/claude-mcp-nurlesen.json`, `aufgabe-mcp.js`). Andere Aufgaben unverändert.
Tipp: `#recherche` in den Auftrag schreiben.

## Dateien
- Neu: `/opt/talamund/wissen/wissen.py`, `/opt/talamund/ki/aufgabe-mcp.js`, `/opt/talamund/ki/claude-mcp-nurlesen.json`
- Angepasst: `ki-claude`, `takt.sh`, `recherche.py`, `abo-aufgabe.sh`, Anweisungen Claude (Abo)/(API)
- Alte Fassungen: `/opt/talamund/vorlagen/backup-schritt3-20261220/`; Rückweg: `/opt/talamund/bruecke/LIESMICH.md`

## Test 20.12.2026
TAL-19/20/21 als Status „Test“ abgelegt. Gemini, Codex und Claude (Abo) fanden TAL-20 und werteten den Testeintrag nicht als Beleg. Echte Ablage nach Freigabe in ERPNext: noch offen.
