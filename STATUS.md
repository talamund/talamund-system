# STATUS – Talamund Multi-Agenten-System

Stand: 17.12.2026

## Aktuelle Phase
Phase 0 abgeschlossen (17.12.2026). Jetzt Phase 1, siehe unten.

## Rahmen (geändert am 17.12.2026)
- Vollzeit verfügbar, kein Umsatzdruck. Aufbau des Systems hat Priorität.
- Damit entfällt die Empfehlung aus der früheren Prüfung ("erst Bücher, dann Plattform").
- Budget: Abos + max. 50 €/Monat API (hartes Limit), 200 € einmalig.

## Vorarbeit (gelesen)
- Claude-Doc "Talamund-System: Architekturprüfung und 8-Wochen-Plan" (17.12.2026)
- Gemini-Bericht "Architektur-Audit und Produktstrategie für Talamund"
- ChatGPT-Bericht "Talamund Architektur und Strategie" (Word-Datei, 17.12.2026)
- Achtung: Gemini und ChatGPT nennen n8n 3.x; auf npm gibt es keine 3.x, aktuell ist 2.50.15. In Phase 0 nur selbst geprüfte Angaben übernehmen.

## Geklärt (17.12.2026)
- Abos: Claude Pro, Google AI Pro, ChatGPT Plus.
- Ablage: privates Repo talamund/talamund-system (dieses Repo).
- Anima Board: nicht produktiv, keine Abläufe übernehmen. Gremium vorgemerkt (IDEEN.md).

## Ergebnis Phase 0 – ABGENOMMEN am 17.12.2026
- Prüfbericht: https://claude.ai/artifact/Ukm21ztbpKqV88h89Yuvgc
- Notizen zum Paperclip-Test: docs/phase0/paperclip-test.md
- Empfehlung: Paperclip als Orchestrator mit fünf Auflagen.

## Entscheidungen bei Abnahme (17.12.2026)
- Orchestrator: Paperclip, mit den fünf Auflagen aus dem Bericht.
- Gemini: unverändertes `agy` (Google AI Pro) über eigenen Adapter. NICHT Paperclips Antigravity-Anschluss.
- API-Schlüssel für alle drei Anbieter (Anthropic, OpenAI, Google) als Ausweichweg, wenn Abos nicht reichen. Gesamtgrenze 50 €/Monat.
- Modell je Aufgabe wählbar (Regeln im Routing, nicht fest pro Agent).

## Aktuelle Phase
Phase 1 (Server, Backup, ERPNext, Raven, Orchestrator, Adapter, Freigaben) – Planung ab 17.12.2026.
- Plan: https://claude.ai/artifact/NzpmhkpPWeNqZnuwVRJKEr (10 Schritte, Abnahmeliste)
- Schritt 1 erledigt (17.12.): Memory Cube M `talamund-1` (4 vCPU, 16 GB, Ubuntu 24.04), selbes Rechenzentrum wie anima-board. Alter Cube anima-board ausgesetzt, nicht gelöscht.
- Schritt 2 erledigt (17.12.): alle Updates, automatische Sicherheitsupdates, Zeitzone Europe/Berlin, Benutzer `admin` (sudo, nur Schlüssel) und `agenten` (ohne sudo/Schlüssel), Tailscale (Name talamund-1), ufw: eingehend nur über tailscale0 (+41641/udp), SSH: kein Root-Login, keine Passwörter (/etc/ssh/sshd_config.d/10-talamund.conf), Kernel 6.8.0-155. Tests: `ssh admin@talamund-1` ok, root abgelehnt, öffentliche IP Port 22 Timeout.
- Wartet auf Karsten: IONOS-Firewallregel Port 22 löschen; Notfallzugang über IONOS-Konsole prüfen (Passwort für admin selbst setzen); Anbieter für Sicherungsspeicher (Schritt 3) freigeben.
