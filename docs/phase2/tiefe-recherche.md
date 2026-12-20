# Phase 2, Schritt 4: Tiefe Recherche

Stand: 20.12.2026

## Auslösen
In Raven (Kanal „auftraege“) oder als ERPNext-ToDo: `#tief <Frage>` (oder Label `tief` in Paperclip).

## Ablauf
1. Claude (Abo) prüft den Wissensordner und zerlegt die Frage in 3–5 Teilfragen.
2. Gemini recherchiert die Teilfragen (Label `recherche`), höchstens 2 gleichzeitig.
3. Codex prüft jede Teilantwort gegen (siehe gegenpruefung.md).
4. Claude (Abo) schreibt den Gesamtbericht im Format der Recherche-Vorlage.
5. Der Bericht geht als ein „KI Entwurf“ nach ERPNext. Nach Freigabe landet er im Wissensordner.

Bei leerem Kontingent: Fallbacks nach routing/regeln.yaml, aber **nie** Claude (API). Sind alle Wege leer, hält der Ablauf an und meldet sich in Raven.

## Dateien auf dem Server
- Neu: `/opt/talamund/routing/tief.py`, `/opt/talamund/vorlagen/tiefe-recherche.md`
- Angepasst: Brücke, Verteiler (setzt bei Stichwort-Erkennung selbst das Label `recherche`), Regeln, Gegenprüfung, Wissensordner
- Alte Fassungen: `/opt/talamund/vorlagen/backup-schritt4-20261220/`; Rückweg: `/opt/talamund/bruecke/LIESMICH.md`

## Echter Test 20.12.2026 (Raven)
Frage: Preisgestaltung und Tantieme bei KDP-Taschenbüchern in Deutschland 2026.
- TAL-22 Auftrag, TAL-23 Zerlegung (5 Teilfragen), TAL-24–28 Recherche, TAL-29–33 Gegenprüfung (in allen 5 Korrekturen), TAL-34 Bericht → KI-00006
- Dauer: ca. 32 Minuten (15:47–16:20). Kosten: 0 € (nur Abos).
- 23/23 Quellen-Links erreichbar, Beispielrechnungen stimmen.
- Behoben danach: Tabellen kamen in ERPNext als Textzeilen an; Fehlalarm bei Datumsprüfung (gleiche Daten, andere Schreibweise). Mit Testdaten geprüft, noch nicht an neuem echten Entwurf.
