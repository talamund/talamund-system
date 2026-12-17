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
- IONOS-Firewall: Port-22-Regel gelöscht (Karsten), NIC-Firewall „Eingehend“ ohne Regeln. Notzugang IONOS-Konsole mit admin-Passwort getestet, Konsole auf deutsche Tastatur.
- Schritt 3 erledigt (17.12.): restic -> IONOS Object Storage, Bucket talamund-backup-center-1508 (eu-central-3, Berlin), eigener Zugriffsschlüssel. Zugangsdaten nur in /etc/restic/env (root, 600), Backup-Passwort in /etc/restic/password + Karstens Passwortmanager. Gesichert: /etc /home /root /opt /var/backups, täglich ca. 03:30 (systemd-Timer talamund-backup), Aufbewahrung 7 Tage/4 Wochen/6 Monate, danach restic check. Erster Snapshot 84ec5065, Wiederherstellung getestet.
- Schritt 4 (17.12.) technisch fertig: ERPNext per frappe_docker in /opt/frappe (Status: /opt/frappe/dc.sh ps), eigenes Image. Versionen: frappe 16.66.0, erpnext 16.64.0, erpnext_germany 16.7.0, eu_einvoice 16.4.0, raven 3.2.0. Site erp.talamund, nur 127.0.0.1:8080, per `tailscale serve` als https://talamund-1.tailc422f1.ts.net. Admin-Passwort in /root/erpnext-admin-password + Karstens Passwortmanager. Nächtliches Backup sichert jetzt auch ERPNext-DB, Dateien, Konfiguration (Fund im Bucket geprüft). Einrichtungsassistent: Talamund media (TM), SKR04, EUR. Raven-Test ok (Kanal allgemein). Kleinunternehmer § 19: Vorlage „Kleinunternehmer § 19 UStG - TM“ Standard, Hinweissatz als Standard-Verkaufsbedingung, Artikel-Steuervorlagen automatisch hinzufügen AUS, Erlöskonto 4185; Geschäftsjahr 2026 angelegt; mit Rechnungsentwurf getestet (Druckformat Sales Invoice Classic). Vor erster echter Rechnung: Steuerbüro klären (§ 19, SKR04), Firmendaten/Steuernummer eintragen. Wiederherstellungstest ERPNext aus IONOS-Bucket in getrennter Testumgebung bestanden (17.12., Zurückspielen 32 s; Firma, Konten, Steuervorlagen, Benutzer, Raven, Dateien identisch). Offen: Test auf frischem Server (Schritt 10), E-Mail-Versand aus ERPNext.
- Schritt 5 erledigt (17.12.): KI-Benutzer ki-recherche, ki-inhalte, ki-crm, ki-buchhaltung (@talamund.local) mit je eigener Rolle, nur API (kein Desk), Schlüssel in /root/ki-api-keys (root, 600), Rechte-Skript /opt/frappe/talamund/ki-rollen.py. 69 Prüfungen ok: Entwürfe anlegen ja; buchen, stornieren, löschen, teilen, mailen, Rechte ändern nein. Grundrechte (Role All) nur für ToDo, File, Contact bei Nicht-Desk-Benutzern eingeschränkt. MCP für KI-Benutzer gesperrt (Freigabe je Rolle unter Systemeinstellungen > AI Agents). Hinweis: ki-buchhaltung kann auch fremde Entwürfe ändern; nach ERPNext-Updates Rechte neu prüfen.
- Schritt 6 erledigt (17.12.): Paperclip 2026.1214.0 (Node 24.24.0) als systemd-Dienst unter Benutzer `agenten` (kein sudo/docker), nur 127.0.0.1, per `tailscale serve` https://talamund-1.tailc422f1.ts.net:8443. Firma „Talamund media“, Karsten einziger Admin. Registrierung zu, Anmelde-Bremse an, Telemetrie/Feedback/Hersteller-News aus, neue Agenten nur mit Freigabe, Skills für Agenten gesperrt, Budget 50 USD/Monat (Warnung 80 %, harter Stopp), keine Plugins/kein Antigravity. Stündliche Paperclip-DB-Sicherung im nächtlichen restic. RAM ca. 730 MB.
- VOR dem ersten Agenten (Schritt 7): Agenten von Paperclips Schlüsseln trennen (eigener Linux-Benutzer/Sandbox), max. 1 gleichzeitiger Lauf je Agent, Arbeitsordner /home/agenten/workspaces, skip-permissions je Agent prüfen. Agent „General“ existiert (pausiert, ohne KI) – nicht starten.
- Offen zum Backup: Warnung bei Fehlschlag; später zweite Kopie an anderem Ort und eigener IONOS-Benutzer nur für den Backup-Bucket (Phase 4).
