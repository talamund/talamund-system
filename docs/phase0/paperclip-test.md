# Paperclip-Test (17.12.2026)

Version: paperclipai 2026.1214.0 (npm), Lizenz MIT.
Umgebung: Cloud-Testcontainer, 4 CPU, 16 GB RAM, Ubuntu 24.04, Node.js 24.24.0. Nicht Karstens Server.

## Ablauf
1. `npx paperclipai@2026.1214.0 onboard --yes --run --no-install-service -d <datenordner>`
   - Läuft nicht als root (eingebaute PostgreSQL verweigert). Eigener Benutzer nötig.
   - Node.js >= 24.11 nötig.
2. Firma "Talamund Test" per CLI angelegt (`paperclipai company create`).
3. Agent mit Adapter `process` (Shell-Skript) angelegt, fortgesetzt (`agent resume`).
4. Aufgabe TAL-1 dem Agenten zugewiesen -> Agent lief nach ~1 s. Paperclip übergibt dem Skript eigene API-Zugangsdaten (PAPERCLIP_API_KEY u. a.) zum Rückmelden.

## Messwerte
- RAM (PSS) Leerlauf nach Läufen: ~1,06 GB (Node-Server ~0,8 GB + PostgreSQL).
- Platte: Programm 3,3 GB, Daten 0,1 GB.
- Start bis bereit: ~16 s (davon DB 15 s beim ersten Start).

## Befunde aus Doku/Code
- Telemetrie ab Werk an. Aus: `PAPERCLIP_TELEMETRY_DISABLED=1` oder `DO_NOT_TRACK=1`.
- DB-Sicherung stündlich, 30 Tage, ab Werk an.
- Claude-Adapter (`claude_local`): offizielles Claude Code; `dangerouslySkipPermissions` ab Werk `true`.
- Codex-Adapter: offizielles Codex CLI, Anmeldung über `~/.codex/auth.json` oder API-Schlüssel.
- Antigravity-Adapter: installiert eine *gepatchte* ACP-Laufzeit (`1.5.2-paperclip.2`) und speichert die Google-Anmeldung selbst -> passt nicht zu "nur unveränderte offizielle Werkzeuge". Alternative: Gemini-API-Schlüssel oder `agy -p` über `process`-Adapter.
- Budgets zählen nur Dollar; Abo-Nutzung = 0 $. Abo-Limits separat beobachten (Reiter Providers).
- Freigaben: Einstellung neuer Agenten, CEO-Strategie, `/plan`-Modus mit Plan-Freigabe.

## Nicht getestet
Echte Claude/Codex/Gemini-Agenten, Handy-Ansicht, Betrieb über Tailscale (`--bind tailnet`), Anmeldemodus.
