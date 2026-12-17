# Schritt 1: Memory Cube M bestellen

Stand: 17.12.2026. Angebot geprüft auf https://cloud.ionos.de/compute/cloud-cubes
Memory Cube M: 4 vCPU, 16 GB RAM, 240 GB NVMe, 0,032 €/Std. = 23,04 € je 30 Tage, minutengenau, keine Mindestlaufzeit.

## A. SSH-Schlüssel auf dem Windows-PC (einmalig)
PowerShell öffnen:
- Prüfen: `type $env:USERPROFILE\.ssh\id_ed25519.pub`
- Falls Fehlermeldung: `ssh-keygen -t ed25519 -C "talamund-server"` (Enter für Standardpfad, Passphrase empfohlen), dann erneut `type ...`
- Die ausgegebene Zeile (beginnt mit `ssh-ed25519`) ist der ÖFFENTLICHE Schlüssel. Nur diesen verwenden. Die Datei ohne `.pub` nie weitergeben.

## B. Cube im Data Center Designer (DCD)
1. https://dcd.ionos.com anmelden.
2. Neues Rechenzentrum: Name `talamund`, Standort Deutschland (Frankfurt oder Berlin). Getrennt vom Anima Board.
3. Element "Cube" auf die Fläche ziehen, Vorlage **Memory Cube M**, Name `talamund-1`.
4. Image: **Ubuntu 24.04 LTS** (öffentliches IONOS-Image).
5. SSH-Schlüssel: den öffentlichen Schlüssel aus A einfügen. Kein Root-Passwort per Chat teilen.
6. Netzwerk: Cube mit dem Internet-Zugang verbinden (öffentliche IP).
7. Firewall an der Netzwerkkarte aktivieren: eingehend nur TCP 22 (SSH) erlauben, wenn möglich nur von deiner eigenen IP. Wird nach Tailscale-Einrichtung (Schritt 2) geschlossen.
8. "Änderungen übernehmen" / bereitstellen. Dauert wenige Minuten.
9. Öffentliche IP notieren und Claude mitteilen. Die IP ist kein Geheimnis.

## Danach (Schritt 2, durch Claude über Karstens PC)
Tailscale, Firewall zu, automatische Updates, Benutzer `admin` und `agenten`.
