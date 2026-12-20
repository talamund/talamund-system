# talamund-1 auf einem neuen Server wiederherstellen

Getestet am 19.12.2026 auf einem leeren Memory Cube M (`talamund-test`, Ubuntu 24.04) mit dem Backup vom 19.12.2026, 10:00 Uhr.
**Dauer:** rund 27 Minuten vom Einrichten bis zur ERPNext-Anmeldeseite, inklusive Wartezeiten. Davon 3 Minuten Grundlage, 41 Sekunden Backup holen, 15 Minuten ERPNext bauen. Mit Anlegen des Servers und Prüfen etwa eine Stunde einplanen.

Schritte mit **(nicht getestet)** gehören zum Ernstfall, liefen im Test aber nicht.

## Das muss im Passwort-Manager stehen
- S3-Schlüssel-ID und geheimer S3-Schlüssel (IONOS Object Storage)
- restic-Passwort. Ohne dieses Passwort ist das Backup wertlos.
- Region: `eu-central-3`
- Adresse: `s3:https://s3.eu-central-3.ionoscloud.com/talamund-backup-center-1508`
- Zugänge zu IONOS und Tailscale, Anmeldungen für ERPNext und Paperclip
- Seafile: S3-Schlüssel des IONOS-Benutzers „seafile“ und das Seafile-Admin-Passwort (karsten@talamund.local)

## Regeln gegen Doppelbetrieb
- Läuft talamund-1 noch, darf der neue Server **nie** ins Backup schreiben: kein `restic backup`, `forget` oder `prune`, kein Backup-Timer.
- restic beim Wiederherstellen immer mit `--no-lock` aufrufen.
- Paperclip startet mit pausierten Agenten und abgeschaltetem Zeitplan, ERPNext mit stummem Mailversand und ohne Zeitplaner.
- Die KI-Anmeldungen unter `/home/ki` nur übernehmen, wenn der alte Server endgültig aus ist.

## 1. Server anlegen
IONOS: Memory Cube M. **Vor** dem Bereitstellen am Laufwerk Ubuntu 24.04 und den öffentlichen SSH-Schlüssel eintragen, nachträglich geht das nicht. Firewall: nur TCP 22 von der eigenen IP-Adresse. Dann als root anmelden.

## 2. Grundlage
```bash
export DEBIAN_FRONTEND=noninteractive
hostnamectl set-hostname NAME && timedatectl set-timezone Europe/Berlin
echo "127.0.1.1 NAME" >> /etc/hosts
apt-get update && apt-get -y install ca-certificates curl
install -m 755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.noarmor.gpg -o /usr/share/keyrings/tailscale-archive-keyring.gpg
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.tailscale-keyring.list -o /etc/apt/sources.list.d/tailscale.list
printf 'Types: deb\nURIs: https://download.docker.com/linux/ubuntu\nSuites: noble\nComponents: stable\nArchitectures: amd64\nSigned-By: /etc/apt/keyrings/docker.asc\n' > /etc/apt/sources.list.d/docker.sources
apt-get update && apt-get -y full-upgrade
apt-get -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin restic tailscale jq git bubblewrap nano
reboot
```
Danach `tailscale up --hostname=NAME --accept-dns=false` und den Link bestätigen. Im Ernstfall das alte Gerät vorher in Tailscale entfernen, damit der Name `talamund-1` frei ist **(nicht getestet)**.

## 3. Backup-Zugang eintragen
```bash
install -d -m 700 /etc/restic && umask 077
printf 'AWS_ACCESS_KEY_ID=\nAWS_SECRET_ACCESS_KEY=\nAWS_DEFAULT_REGION=eu-central-3\nRESTIC_REPOSITORY=s3:https://s3.eu-central-3.ionoscloud.com/talamund-backup-center-1508\nRESTIC_PASSWORD_FILE=/etc/restic/password\n' > /etc/restic/env
nano /etc/restic/env        # die zwei Schlüssel eintragen
nano /etc/restic/password   # nur das restic-Passwort
set -a; . /etc/restic/env; set +a
restic --no-lock snapshots
```

## 4. Backup in einen Nebenordner holen
```bash
install -d -m 700 /wieder
restic --no-lock restore latest --target /wieder \
  --exclude '/home/ki/.claude/.credentials.json' --exclude '/home/ki/**/auth.json' --exclude '/home/ki/**/*oauth-token*'
```
Die drei `--exclude` lassen die KI-Anmeldungen weg. Ist der alte Server endgültig aus, können sie entfallen **(nicht getestet)**, sonst meldet man die KI-Programme später neu an.

## 5. Benutzer und Programme
```bash
W=/wieder
groupadd -g 1001 agenten; groupadd -g 1002 ki; groupadd -g 1003 kiarbeit
useradd -u 1000 -g 110 -G sudo,users,docker -s /bin/bash -M -d /home/admin admin
useradd -u 1001 -g 1001 -G users,kiarbeit -s /bin/bash -M -d /home/agenten agenten
useradd -u 1002 -g 1002 -G kiarbeit -s /bin/bash -M -d /home/ki ki
for p in home/admin home/agenten home/ki opt/frappe opt/node opt/paperclip opt/talamund; do cp -a $W/$p /$p; done
K=/opt/talamund/ki
install -d -m 755 /usr/local/lib/ki; install -m 644 $K/ki-wrapper-common /usr/local/lib/ki/
install -m 755 $K/ki-agy $K/ki-claude $K/ki-codex $K/ki-claude-api /usr/local/bin/
install -m 755 $K/claude-weiche /usr/local/bin/claude
visudo -cf $K/agenten-ki && install -m 440 $K/agenten-ki /etc/sudoers.d/agenten-ki
install -d -o agenten -g kiarbeit -m 2750 /var/lib/ki-stage
install -d -o agenten -g agenten -m 750 /var/log/talamund /var/lib/talamund
```
Vor `useradd` mit `getent group 110` prüfen, dass die Gruppe 110 `admin` heißt. Nur im Ernstfall zusätzlich **(nicht getestet)**: `cp -a $W/etc/ki $W/etc/talamund /etc/` und `cp -a $W/etc/sudoers.d/90-admin /etc/sudoers.d/`.

## 6. ERPNext bauen (15 Minuten, läuft neben Schritt 7)
```bash
bash /opt/frappe/build.sh > /root/bau.log 2>&1 &
```

## 7. Paperclip
Paperclip hat keinen Befehl zum Einspielen. Die Dateien unter `db` wurden im laufenden Betrieb kopiert und sind nicht verlässlich, deshalb die Sicherung (`.sql.gz`) in eine leere Datenbank einspielen.

`/opt/paperclip/wiederherstellen.mjs`:
```js
import { createRequire } from "node:module";
const N = "/opt/paperclip/lib/node_modules/paperclipai/node_modules/";
const { runDatabaseRestore } = await import(N + "@paperclipai/db/dist/index.js");
const pg = (await import(createRequire(N + "@paperclipai/db/dist/index.js").resolve("postgres"))).default;
const basis = "postgres://paperclip:paperclip@127.0.0.1:54329/";
const a = pg(basis + "postgres", { max: 1 }); await a`CREATE DATABASE paperclip`; await a.end();
await runDatabaseRestore({ connectionString: basis + "paperclip", backupFile: process.argv[2] });
const s = pg(basis + "paperclip", { max: 1 });
console.log("vorher", JSON.stringify(await s`SELECT name, status FROM agents ORDER BY name`));
await s`UPDATE agents SET status = 'paused'`;
await s.end();
```
`/tmp/pcdb.sh`:
```bash
set -e; umask 077; export PATH=/opt/node/bin:$PATH; cd /home/agenten
I=/home/agenten/.paperclip/instances/default
P=/opt/paperclip/lib/node_modules/paperclipai/node_modules/@embedded-postgres/linux-x64/native
export LD_LIBRARY_PATH=$P/lib
mv $I/db $I/db.kopie
printf paperclip > $I/.pw
$P/bin/initdb -D $I/db -U paperclip --auth=password --pwfile=$I/.pw --encoding=UTF8 --locale=C --lc-messages=C; rm $I/.pw
$P/bin/pg_ctl -D $I/db -o "-p 54329 -h 127.0.0.1 -k /tmp" -l $I/db-einspielen.log -w start
trap '$P/bin/pg_ctl -D $I/db -w stop' EXIT
node /opt/paperclip/wiederherstellen.mjs "$(ls $I/data/backups/paperclip-*.sql.gz | tail -1)"
```
Einspielen und ohne Zeitplan starten:
```bash
chmod 644 /opt/paperclip/wiederherstellen.mjs /tmp/pcdb.sh
sudo -u agenten -H bash /tmp/pcdb.sh
cp -a /wieder/etc/systemd/system/paperclip.service /wieder/etc/systemd/system/paperclip.service.d /etc/systemd/system/
printf '[Service]\nEnvironment=HEARTBEAT_SCHEDULER_ENABLED=false\nEnvironment=PAPERCLIP_DB_BACKUP_ENABLED=false\n' > /etc/systemd/system/paperclip.service.d/99-test.conf
systemctl daemon-reload && systemctl start paperclip
curl -s http://127.0.0.1:3100/api/health
```
Heißt der Server anders als `talamund-1`, den Namen in `config.json` (`/home/agenten/.paperclip/instances/default/`) ersetzen und in `99-test.conf` `Environment=PAPERCLIP_PUBLIC_URL=https://NAME.tailc422f1.ts.net:8443` ergänzen. Die Liste „vorher“ aufheben: Sie zeigt, welche Agenten schon vor dem Ausfall pausiert waren (im Test nur General).

## 8. ERPNext
Erst wenn der Bau fertig ist und `docker images` `talamund/erpnext:16.64.0` zeigt:
```bash
DC=/opt/frappe/dc.sh; SITE=erp.talamund; f() { $DC exec -T backend "$@" </dev/null; }
B=$(ls -d /wieder/var/backups/erpnext/20* | tail -1); P=/tmp/wieder/$(basename $B/*-database.sql.gz -database.sql.gz)
PW=$(sed -n 's/^DB_PASSWORD=//p' /opt/frappe/.env)
$DC up -d db redis-cache redis-queue          # warten, bis "$DC ps" bei db "healthy" zeigt
$DC up -d --no-deps configurator; docker wait frappe-configurator-1
$DC up -d --no-deps backend
$DC cp $B backend:/tmp/wieder; $DC exec -T -u root backend chown -R frappe /tmp/wieder
f bench new-site $SITE --mariadb-user-host-login-scope=% --db-root-username root --db-root-password "$PW" --admin-password "$(openssl rand -hex 24)"
f bench --site $SITE set-config -p mute_emails 1
f bench --site $SITE set-config -p pause_scheduler 1
f bench --site $SITE --force restore $P-database.sql.gz --db-root-username root --db-root-password "$PW" --with-public-files $P-files.tar --with-private-files $P-private-files.tar
$DC exec -T backend bash -c 'cd sites && ../env/bin/python -' <<'E'
import json, glob
alt = json.load(open(glob.glob("/tmp/wieder/*site_config*.json")[0])); p = "erp.talamund/site_config.json"; neu = json.load(open(p))
for k in ("encryption_key", "flow_server_secret", "host_name"):
    if k in alt: neu[k] = alt[k]
json.dump(neu, open(p, "w"), indent=1)
E
f bench --site $SITE scheduler disable; f rm -rf /tmp/wieder; f bench --site $SITE clear-cache
$DC up -d --no-deps websocket frontend
```
Ohne den alten `encryption_key` sind gespeicherte Passwörter und API-Schlüssel unlesbar. Heißt der Server anders, `host_name` anpassen.

## 9. Zugang und Prüfung
```bash
tailscale serve --bg --https=443 http://127.0.0.1:8080
tailscale serve --bg --https=8443 http://127.0.0.1:3100
```
Prüfen: Anmeldung in ERPNext und Paperclip mit den gewohnten Passwörtern, Firma und Kontenrahmen SKR04, Raven-Kanäle und Nachrichten, KI-Entwürfe, Paperclip-Aufgaben, Agenten und Budgets (Firma 50 $, Claude (API) 20 $).

## 10. Ernstfall: wieder in Betrieb nehmen (nicht getestet)
Nur wenn der alte Server endgültig aus ist.
1. KI-Programme als Benutzer `ki` neu anmelden, falls die Anmeldungen weggelassen wurden.
2. ERPNext: `mute_emails` und `pause_scheduler` auf 0 setzen, `f bench --site erp.talamund scheduler enable`, dann `/opt/frappe/dc.sh up -d`.
3. Paperclip: `99-test.conf` löschen, `systemctl daemon-reload && systemctl enable paperclip && systemctl restart paperclip`. Agenten im Board einzeln wieder einschalten, den Verteiler zuletzt.
4. Backup: Skript `/usr/local/sbin/talamund-backup` (root, 700) aus dem Backup bzw. Anhang, `talamund-backup.service` und `.timer` aus `/wieder/etc/systemd/system/`, dann `systemctl enable --now talamund-backup.timer`.
5. Absicherung zuletzt: zuerst prüfen, dass `ssh admin@NAME` **über Tailscale** klappt. Dann `/wieder/etc/ssh/sshd_config.d/10-talamund.conf` übernehmen und `ufw` einrichten: `ufw allow in on tailscale0`, `ufw allow 41641/udp`, `ufw enable`. Danach ist SSH nur noch über Tailscale möglich.
6. `/wieder` löschen, dort liegen Zugangsdaten.

## 11. Seafile (nicht getestet, seit 20.12.2026)
Die Dateien liegen **nicht** im Backup, sondern in eigenen Buckets (`talamund-seafile-commit-1508`, `-fs-1508`, `-block-1508`, eu-central-3). Das Backup enthält nur die Seafile-Datenbank (`/var/backups/seafile/<Zeit>/seafile-db.sql.gz`) und die Konfiguration (`/opt/seafile`, `/opt/seafile-data/seafile/conf`). Mit beidem greift ein neuer Server wieder auf dieselben Buckets zu. Die Rücksicherung der Datenbank aus restic in einen Wegwerf-Container wurde am 20.12.2026 getestet (alle 195 Tabellen, Zahlen gleich), ein kompletter Neuaufbau noch nicht.

**Doppelbetrieb:** Läuft talamund-1 noch, teilt sich ein Test-Server dieselben Buckets. Dort dann nichts hochladen und den Timer `seafile-gc` **nicht** einrichten, sonst kann die Bereinigung Daten des echten Servers löschen.

```bash
cp -a /wieder/opt/seafile /opt/seafile
mkdir -p /opt/seafile-data/seafile
cp -a /wieder/opt/seafile-data/seafile/conf /opt/seafile-data/seafile/conf
cd /opt/seafile && docker compose up -d db
sleep 20
gzip -dc "$(ls -d /wieder/var/backups/seafile/20* | sort | tail -1)/seafile-db.sql.gz" \
  | docker exec -i seafile-mysql sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mariadb -u root'
docker compose up -d
tailscale serve --bg --https=9443 http://127.0.0.1:8090
```
Heißt der Server anders, in `/opt/seafile/.env` `SEAFILE_SERVER_HOSTNAME` und `CSRF_TRUSTED_ORIGINS` anpassen. Prüfen: Anmeldung unter `https://NAME:9443`, Bibliotheken sichtbar, eine Datei herunterladen. Im Ernstfall danach `seafile-gc.service` und `.timer` aus `/wieder/etc/systemd/system/` übernehmen und `systemctl enable --now seafile-gc.timer`.

## Anhang: Backup-Skript
Liegt in `/usr/local/sbin/talamund-backup`. Seit dem 19.12.2026 sichert es auch sich selbst, die KI-Startskripte, den Merkstand der Brücke und die Protokolle, seit dem 20.12.2026 auch die Seafile-Datenbank. In älteren Ständen fehlt das.

Rechte: root, 700. Stand 20.12.2026 (mit Seafile-Schritt), SHA-256 f1c63ee87e46160b104b3a60d626617aac7b9e3fa63d139b64955221ede1843a. Keine Geheimnisse, Zugangsdaten nur aus /etc/restic/env.

```bash
#!/bin/bash
# Taegliches Backup von talamund-1 mit restic auf IONOS Object Storage.
# Zugangsdaten: /etc/restic/env, Backup-Passwort: /etc/restic/password
set -euo pipefail
export HOME=/root

# --- ERPNext: Datenbank, Dateien und Site-Konfiguration sichern -------------
ERP_ZIEL=/var/backups/erpnext
erp_backup() {
  local ts quelle
  ts=$(date +%Y%m%d-%H%M%S)
  quelle=/tmp/erpnext-sicherung
  install -d -m 700 "$ERP_ZIEL" || return 1
  rm -rf "$ERP_ZIEL"/.neu
  /opt/frappe/dc.sh exec -T backend bash -c "rm -rf $quelle && mkdir -p $quelle" </dev/null || return 1
  /opt/frappe/dc.sh exec -T backend bench --site erp.talamund backup --with-files --backup-path "$quelle" </dev/null || return 1
  /opt/frappe/dc.sh cp "backend:$quelle" "$ERP_ZIEL/.neu" || return 1
  /opt/frappe/dc.sh exec -T backend rm -rf "$quelle" </dev/null || return 1
  gzip -t "$ERP_ZIEL"/.neu/*-database.sql.gz || return 1
  chown -R root:root "$ERP_ZIEL/.neu" && chmod -R go= "$ERP_ZIEL/.neu" || return 1
  mv "$ERP_ZIEL/.neu" "$ERP_ZIEL/$ts" || return 1
  # nur die letzten 3 lokalen Staende behalten
  find "$ERP_ZIEL" -mindepth 1 -maxdepth 1 -type d -name '20*' | sort | head -n -3 | xargs -r rm -rf
}
erp_ok=1
echo "ERPNext-Sicherung startet"
if erp_backup; then echo "ERPNext-Sicherung fertig"; else erp_ok=0; echo "FEHLER: ERPNext-Sicherung fehlgeschlagen, das uebrige Backup laeuft weiter"; fi

# --- Paperclip: frische Datenbank-Sicherung (zusaetzlich zur stuendlichen) -----
pc_backup() {
  local ziel=/home/agenten/.paperclip/instances/default/data/backups neu
  sudo -u agenten -H env -C /home/agenten PATH=/opt/node/bin:/opt/paperclip/bin:/usr/bin:/bin \
    PAPERCLIP_TELEMETRY_DISABLED=1 DO_NOT_TRACK=1 bash -c 'umask 077; timeout 600 paperclipai db:backup --json' </dev/null >/dev/null || return 1
  neu=$(find "$ziel" -name 'paperclip-*.sql.gz' -mmin -15 | sort | tail -1)
  [ -n "$neu" ] && gzip -t "$neu" || return 1
}
pc_ok=1
echo "Paperclip-Sicherung startet"
if pc_backup; then echo "Paperclip-Sicherung fertig"; else pc_ok=0; echo "FEHLER: Paperclip-Sicherung fehlgeschlagen, das uebrige Backup laeuft weiter"; fi

# --- Seafile: Datenbanken sichern (Dateiinhalte liegen in den IONOS-Buckets) --
SF_ZIEL=/var/backups/seafile
sf_backup() {
  local ts
  ts=$(date +%Y%m%d-%H%M%S)
  install -d -m 700 "$SF_ZIEL" || return 1
  rm -rf "$SF_ZIEL/.neu"
  install -d -m 700 "$SF_ZIEL/.neu" || return 1
  # Das Passwort kommt aus der Umgebung des Containers, nicht von der Kommandozeile
  docker exec seafile-mysql sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" exec mariadb-dump -u root --single-transaction --quick --routines --triggers --databases ccnet_db seafile_db seahub_db' </dev/null \
    | (umask 077; gzip > "$SF_ZIEL/.neu/seafile-db.sql.gz") || return 1
  gzip -dc "$SF_ZIEL/.neu/seafile-db.sql.gz" | tail -n 1 | grep -q 'Dump completed' || return 1
  mv "$SF_ZIEL/.neu" "$SF_ZIEL/$ts" || return 1
  # nur die letzten 3 lokalen Staende behalten
  find "$SF_ZIEL" -mindepth 1 -maxdepth 1 -type d -name '20*' | sort | head -n -3 | xargs -r rm -rf
}
sf_ok=1
echo "Seafile-Sicherung startet"
if sf_backup; then echo "Seafile-Sicherung fertig"; else sf_ok=0; echo "FEHLER: Seafile-Sicherung fehlgeschlagen, das uebrige Backup laeuft weiter"; fi

# --- restic -----------------------------------------------------------------
set -a
. /etc/restic/env
set +a
export RESTIC_CACHE_DIR=/var/cache/restic

echo "Backup startet"
restic backup /etc /home /root /opt /var/backups \
  /usr/local/bin /usr/local/sbin /usr/local/lib/ki /var/lib/talamund /var/log/talamund \
  --exclude /opt/seafile-mysql \
  --exclude /opt/seafile-data/seafile/seafile-data/httptemp \
  --exclude /opt/seafile-data/seafile/seafile-data/tmpfiles \
  --exclude-caches --tag auto
echo "Alte Staende aufraeumen"
restic forget --group-by host,tags --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
echo "Backup-Speicher pruefen"
restic check
if [ "$erp_ok" -ne 1 ]; then echo "Backup beendet, aber OHNE neue ERPNext-Sicherung"; exit 1; fi
if [ "$pc_ok" -ne 1 ]; then echo "Backup beendet, aber OHNE neue Paperclip-Sicherung"; exit 1; fi
if [ "$sf_ok" -ne 1 ]; then echo "Backup beendet, aber OHNE neue Seafile-Sicherung"; exit 1; fi
echo "Backup erfolgreich beendet"
```
