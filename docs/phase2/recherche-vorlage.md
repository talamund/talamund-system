# Recherche-Vorlage (Phase 2, Schritt 1)

Gilt für jeden Agenten, der eine Recherche bearbeitet (Gemini, Claude, Codex).
Auf dem Server liegt diese Datei unter `/opt/talamund/vorlagen/recherche-vorlage.md`
und wird in die Anweisungen der Agenten eingebunden.

## 1. Auftrag (füllt Karsten oder der Verteiler aus)

- **Frage:** ein Satz
- **Zweck:** wofür das Ergebnis gebraucht wird (z. B. Buchidee prüfen, Preis vergleichen)
- **Tiefe:** `kurz` (1 Antwort, 3 bis 5 Quellen) · `normal` (bis 10 Quellen) · `tief` (Teilfragen, siehe Schritt 4)
- **Markt/Sprache:** Standard Deutschland, deutschsprachig
- **Stand:** Datum, ab dem Quellen zählen (Standard: letzte 24 Monate)

Fehlt etwas, nimmt der Agent den Standard und schreibt das unter „Annahmen“.

## 2. Antwortformat (immer gleich)

```
## Kurzantwort
2 bis 4 Sätze, die die Frage beantworten. Zahlen mit Einheit und Jahr.

## Belege
| Aussage | Beleg | Quelle |
| --- | --- | --- |
| … | [F] / [S] / [U] | [1] |

## Quellen
[1] Titel – Herausgeber – Link – Datum der Seite – abgerufen am JJJJ-MM-TT

## Annahmen und Lücken
- was nicht gefunden wurde, was geschätzt ist

## Nächster Schritt
- ein Satz, was Karsten damit tun kann
```

Belegzeichen:
- **[F] Fakt:** steht so in einer geöffneten Quelle (Seite wirklich aufgerufen, nicht nur Suchtreffer).
- **[S] Schätzung:** aus Fakten abgeleitet; Rechenweg in einem Halbsatz.
- **[U] Unbelegt:** Behauptung ohne prüfbare Quelle (z. B. Zahlen aus Webinaren, Werbeseiten). Nie als Fakt weitergeben.

## 3. Feste Regeln

1. Erst im Wissensordner nachsehen (`/srv/talamund/wissen/`, ab Schritt 3). Vorhandenes Wissen nennen und nur Neues suchen.
2. Jede Zahl braucht eine Quelle mit Link und Datum. Ohne Quelle: [U] oder weglassen.
3. Bevorzugt Primärquellen: Behörden, Verbände (z. B. Börsenverein), Hilfeseiten des Anbieters (z. B. KDP), Studien. Blogs und Foren nur als [S] oder [U].
4. Vertrauliches nie in Suchbegriffe: keine Namen von Kunden, keine eigenen Umsätze, kein Material von Karstens Festplatte. Suchbegriffe gehen an Google.
5. Amazon nicht automatisch auslesen. Verkaufsränge kommen von Karsten per Checkliste.
6. Keine Anmeldung auf Webseiten, keine Downloads, keine Formulare absenden.
7. Widersprechen sich Quellen, beide nennen und sagen, welche neuer oder näher an der Primärquelle ist.
8. Höchstens eine DIN-A4-Seite für `kurz`, zwei für `normal`. Kein Füllstoff, keine Wiederholung der Frage.
9. Ergebnis geht als Entwurf an Karsten (Doctype „KI Entwurf“). Erst nach Freigabe kommt es in den Wissensordner.

## 4. Test (Abnahme Schritt 1)

Drei Probefragen, jede mit Tiefe `kurz`:
1. Wie viele neue Titel darf ein KDP-Konto derzeit pro Woche und Format veröffentlichen?
2. Wie hoch war der Umsatz des deutschen Buchmarkts 2025 laut Börsenverein?
3. Was kostet ein Lektorat für ein Sachbuch in Deutschland üblicherweise pro Normseite?

Bestanden, wenn alle drei im Antwortformat kommen und jede genannte Quelle erreichbar ist (HTTP-Status 200, Inhalt passt zur Aussage).
