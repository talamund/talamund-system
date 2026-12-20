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
- Schritt 7 Teil A erledigt (18.12.): Agenten laufen als Linux-Benutzer `ki` (kein sudo/docker, kein Zugriff auf Paperclip-Schlüssel, ERPNext, /root, restic) über Wrapper /usr/local/bin/ki-claude, ki-codex, ki-agy (sudoers /etc/sudoers.d/agenten-ki; paperclip.service mit NoNewPrivileges=no, Freigabe Karsten). Claude Code 2.1.352 (claude_local), Codex 0.179.0 und agy 1.6.0 über Skript /opt/talamund/adapter/abo-aufgabe.sh (process-Adapter; Codex-Login bleibt nur bei ki, Entscheidung Karsten: Variante A). bubblewrap + AppArmor-Profil für bwrap (Codex-Sandbox). Je Agent: 1 Lauf, kein Heartbeat, keine Agenten anlegen, skip-permissions aus; Claude darf nur Paperclips Status-Skript ohne Rückfrage. Testaufgaben TAL-1..3 erledigt (7–15 s, 0 $). Budgetregel „Preis unbekannt“ = erlauben (vor API-Agenten strenger regeln!). Board-CLI-Token widerrufen. Anmeldungen der Abos liegen in /home/ki (im verschlüsselten Backup).
- Schritt 7 Teil B erledigt (18.12.): Entscheidungen Karsten: keine Gemini-API, nur ein Gemini-Konto (kein zweites Konto über Paperclip, Sperrgefahr); keine OpenAI-API, stattdessen 375 ChatGPT-Credits (15 €, Auto-Aufladen aus) als Ausweichweg für Codex; Anthropic-API Workspace „Paperclip“, Limit 20 $/Monat, Schlüssel „talamund-1“ läuft 31.12.2027 ab (Erinnerung 01.12.2027). Schlüssel nur in /etc/ki/anthropic.env (root:ki 640, für Paperclip nicht lesbar). Agent „Claude (API)“: Wrapper ki-claude-api mit eigenem CLAUDE_CONFIG_DIR, Weiche /usr/local/bin/claude trennt API und Abo (Paperclip prüft nur diesen Pfad), Paperclip-Geheimnis „Claude API Kennzeichen“ = Platzhalter (nicht ändern, sonst läuft der Agent übers Abo). Sonnet 5.5 Standard, 20 $/Monat harter Stopp, „Preis unbekannt“ für diesen Agenten blockiert, max. ~2 $ pro Lauf, springt nicht automatisch ein. Test TAL-4: 14 s, 0,037 $, korrekt als API-Kosten gebucht. Board-Zugang widerrufen.
- Schritt 8 erledigt (18.12.): Regeln in routing/regeln.yaml (Server: /opt/talamund/routing/regeln.yaml + verteiler.py, Vorversionen in alt-2026-12-18). Agent „Verteiler“ (process-Adapter, ohne KI, 0 $) läuft alle 5 Min, nutzt nur Paperclips kurzlebigen Laufschlüssel, Zusatzrecht tasks:manage_active_checkouts (Freigabe Karsten). Verteilt nur Todo-Aufgaben ohne Zuständigen; Backlog und Handwahl bleiben. Ausweichweg bei Limit-Meldung; alle Wege leer → blockiert, Zuweisung entfernt, Kommentar „Alle Wege leer, bitte entscheiden“. Grund als Kommentar + /var/log/talamund/routing.jsonl. Stichwörter nur am Wortanfang, Labels gehen vor. Tests TAL-5..11 + 35 Trockentests bestanden, ~0,11 $. Achtung: Verteiler-Läufe zählen als „Preis unbekannt“ → Firmenregel muss „erlauben“ bleiben. Echtes leeres Kontingent noch nicht erlebt.
- Schritt 9 erledigt (19.12.): Brücke läuft im Agenten „Verteiler“ (alle 2 Min, 0 $). Eingang: privater Raven-Kanal „auftraege“ (nur Nachrichten von Karsten, Threads/Zitate zählen nicht) oder ERPNext-ToDo an Benutzer „KI Brücke“. Hashtags #recherche/#code/#text/#pruefen → Paperclip-Labels. Ergebnis → DocType „KI Entwurf“ (Status Entwurf/Freigegeben/Abgelehnt; freigeben nur Karsten) + Raven-Antwort mit klickbarem Link. Dateien: /opt/talamund/bruecke (+LIESMICH.md), /opt/frappe/talamund/ki-bruecke.py, Schlüssel /etc/talamund/bruecke.env (root + agenten lesbar, nicht ki), Log /var/log/talamund/bruecke.jsonl. Tests a–d + Handy-Test (TAL-14 → KI-00004 freigegeben) bestanden, 0 $. Hinweis: Benutzer „KI Brücke“ in ERPNext nicht speichern (Raven schaltet ihn sonst ab, Behebung in LIESMICH). Gemini-Websuche (19.12., Entscheidung Karsten): eingebaute Websuche erlaubt, Quellen mit Link+Datum Pflicht; Shell, Downloads, Browser-Steuerung, Erweiterungen fest gesperrt (abo-aufgabe.sh, alt in /opt/talamund/adapter/alt-2026-12-19). agy-Selbstupdate aus (AGY_CLI_DISABLE_AUTO_UPDATE=true in ki-agy), Version 1.6.1, monatlich von Hand aktualisieren. Test TAL-15 → KI-00005, Zahlen gegen Quellen geprüft, 0 $. Brücke löst Google-Weiterleitungen auf (max. 10/Entwurf), markiert tote Weiterleitungen, Nummerierung korrigiert.
- Schritt 10 erledigt (19.12.): Vollständige Wiederherstellung auf frischem Memory Cube M „talamund-test“ in 27 Min (Anleitung docs/betrieb/wiederherstellung.md). ERPNext, Raven, Paperclip, Verteiler, Regeln, Startskripte vollständig; Karsten hat sich auf dem Testserver angemeldet; Testserver und Tailscale-Gerät von Karsten gelöscht. Funde: Region/Repo-Adresse fehlten im Passwort-Manager (von Karsten nachgetragen); Backup-Skript, /usr/local, Merkstand Brücke und Protokolle fehlten im Backup → Skript ergänzt (ab 20.12.). Lauf vom 20.12. erfolgreich, neue Ordner im Snapshot. --group-by host,tags eingebaut (Karsten ja, 19.12.). Seit 20.12. sichert das Skript auch Seafile-Datenbanken (Seafile-Thread; Repo-Kopie des Skripts und Anleitung zieht der Seafile-Thread nach).
- Betriebsanleitung: docs/betrieb/betrieb.md.
- **19.12.2026 14:25: Phase 1 ABGENOMMEN (Karsten).** Abnahmeliste: docs/phase1/abnahme.md. Nächstes: Plan Phase 2 (Recherche/Markt).
- Offen zum Backup: Warnung bei Fehlschlag; später zweite Kopie an anderem Ort und eigener IONOS-Benutzer nur für den Backup-Bucket (Phase 4).

## Seafile (OneDrive-Ersatz)
- 19.12.2026 Plan von Karsten freigegeben (https://claude.ai/artifact/HqDrsf3NkFdhZzJYuAjz99).
- 20.12. eingerichtet: Seafile Pro 14.0.12 in /opt/seafile, eigene MariaDB 10.11 + Redis 8 (RAM-Grenzen 2G/1G/256M), nur 127.0.0.1:8090, https://talamund-1.tailc422f1.ts.net:9443 (tailscale serve). Ohne Caddy, SeaDoc, SeaSearch. Admin karsten@talamund.local (Passwort /root/seafile-admin-password + Passwort-Manager).
- Speicher: 3 Buckets talamund-seafile-commit/fs/block-1508 (eu-central-3), eigener IONOS-Benutzer „seafile“ mit Bucket-Policy; Zugriff auf Backup-Bucket getestet: verweigert. Öffentliche IP: 9443/8090 zu.
- Versionen + Papierkorb 60 Tage, Kontingent 300 GB, seafile-gc.timer monatlich (mit -r, Karsten ja 20.12.).
- Backup-Skript: Seafile-DB-Abzug nach /var/backups/seafile, Ausschlüsse /opt/seafile-mysql und Seafile-Temp. sha256 f1c63ee8…1843a.
- RAM nach Start: 5,4 GiB belegt (vorher 4,6), ERPNext/Paperclip unverändert erreichbar.
- Offen: erster nächtlicher Lauf mit Seafile-Schritt prüfen, Rücksicherung der Seafile-DB testen, PC (SeaDrive) und Handy (App, Kamera-Upload) einrichten, Abnahme.

