# Schritt 9: Brücke ERPNext/Raven ↔ Paperclip

Ziel: Eine Anweisung vom Handy landet ohne Handarbeit als Entwurf in ERPNext.

## Ablauf
1. **Eingang**
   - Raven: Nachricht im Kanal `auftraege` (neu, nur Karsten schreibt dort).
   - ERPNext: ein ToDo, das dem Benutzer „KI Brücke“ zugewiesen wird.
   - Optional Hashtags/Labels: `#recherche`, `#code`, `#text`, `#pruefen` → Paperclip-Label (geht im Verteiler vor Stichwörtern).
2. **Auftrag**: Die Brücke legt in Paperclip eine Aufgabe an (Status Todo, ohne Zuständigen,
   Titel = erste Zeile, Beschreibung = ganze Anweisung + Herkunft). Der Verteiler (Schritt 8) weist sie zu.
   Rückmeldung in Raven als Antwort: „Auftrag TM-x angelegt.“
3. **Ergebnis**: Ist die Aufgabe erledigt, liest die Brücke das Ergebnis (letzter Agenten-Kommentar bzw.
   Arbeitsergebnis) und legt in ERPNext ein Dokument **„KI Entwurf“** an
   (Felder: Titel, Inhalt, Agent, Paperclip-Aufgabe, Quelle, Status Entwurf/Freigegeben/Abgelehnt).
   Rückmeldung in Raven mit Link zum Entwurf. Beim ToDo: Kommentar mit Link.
4. **Freigabe**: Karsten setzt im Entwurf den Status. Die KI kann nicht freigeben.
   Blockierte Aufgaben („Alle Wege leer“) meldet die Brücke ebenfalls in Raven.

## Technik
- Kein KI-Aufruf in der Brücke, 0 $. Polling alle 1–2 Minuten.
- Eigener ERPNext-Benutzer „KI Brücke“ (nur API): Raven-Nachrichten im Kanal `auftraege` lesen und antworten,
  ToDo lesen/kommentieren, „KI Entwurf“ anlegen (nicht freigeben, nicht löschen).
- Schlüssel nur in einer root-geschützten Datei, die nur der Brücken-Prozess lesen kann.
- Jeder Schritt in /var/log/talamund/bruecke.jsonl; doppelte Verarbeitung wird über gespeicherte IDs verhindert.

## Tests
a) Raven-Nachricht „#recherche Markt für KI-Hörbücher, 5 Stichpunkte“ → Paperclip-Auftrag → Gemini → KI Entwurf + Raven-Antwort mit Link.
b) ERPNext-ToDo an „KI Brücke“ → gleicher Weg.
c) Gleiche Nachricht wird nicht doppelt angelegt.
d) KI Brücke kann den Entwurf nicht auf „Freigegeben“ setzen und nichts löschen.
e) Test vom Handy durch Karsten.
