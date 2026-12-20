# server
calcofi.io server setup for R Shiny apps, RStudio IDE, R Plumber API, the legacy PostGIS database, pg_tileserv

> **Outages and post-mortems: [INCIDENTS.md](INCIDENTS.md).** Read it before
> debugging an unreachable server — it has the off-box diagnostic order that
> works while the box is down, and explains why *"ports open but nothing
> answers"* means wedged rather than down. Most recent: 2026-09-08, a single
> unconstrained ERDDAP request wedged the whole VM for 5 h 40 m.

## Shiny apps (`app.calcofi.io`)

Shiny apps are served by `shiny-server` in the `rstudio` container from the
`shiny_apps` volume (`/srv/shiny-server`). The [`CalCOFI/apps`](https://github.com/CalCOFI/apps)
repo is cloned on the host at `/share/github/CalCOFI/apps`, and each app is
symlinked into `/srv/shiny-server` (e.g. `/srv/shiny-server/ctd → …/apps/ctd-viz`).
**To deploy an app change:** `ssh calcofi`, then
`cd /share/github/CalCOFI/apps && git pull && touch <app>/restart.txt`. See the
[Deploy section in `CalCOFI/apps`](https://github.com/CalCOFI/apps#deploy) for details.

## ERDDAP

The `erddap` service (https://erddap.calcofi.io) bind-mounts its config from the
[`CalCOFI/erddap`](https://github.com/CalCOFI/erddap) repo, which **must be cloned
on the host** at the path referenced in `docker-compose.yml`:

```bash
git clone https://github.com/CalCOFI/erddap.git /share/github/CalCOFI/erddap
```

That repo provides `content/setup.xml` and `content/datasets.xml`. Site-specific
values (`baseUrl`, `baseHttpsUrl`, `admin*`, ...) are overridden at runtime by the
`ERDDAP_*` environment variables in this repo's `docker-compose.yml`.

**Gotcha:** if that clone is missing, Docker silently auto-creates an *empty* mount
directory, ERDDAP starts with no `setup.xml`, and every request to `/erddap`
returns `HTTP Status 404 – Not Found` with no obvious cause. The `erddap_init`
one-shot service in `docker-compose.yml` self-heals this by cloning the config if
`content/setup.xml` is absent (and `erddap` `depends_on` it completing). Note that
`setup.xml` must be the *complete* ERDDAP default — a minimal file is rejected at
startup because ERDDAP requires `categoryAttributes`, `admin*`, `accessConstraints`,
`fees`, `keywords`, `flagKeyKey`, and the logo-file settings to be present.

### Unconstrained bulk downloads are refused

`caddy/Caddyfile` refuses a `tabledap`/`griddap` data request that carries **no
query string** (the `@bulk_data` matcher) with a 403 that explains how to
constrain it. `tabledap/{dataset}.json` with no query means "the whole table",
and on 2026-09-08 one such request from a crawler wedged the entire VM for
5 h 40 m — ERDDAP does not stop building a response when the client
disconnects. Full write-up: [INCIDENTS.md](INCIDENTS.md).

Metadata outputs (`.das`, `.dds`, `.fgdc`, `.iso19115`, `.html`, `.graph`,
`.subset`, `.ncHeader`, `.nccsvMetadata`) are unaffected, and so is any request
with a query string. If a user reports a 403 on a bulk download, the answer is
to add a column list and a bound, or to point them at the release Parquet —
not to remove the guard.

After editing the Caddyfile, **validate before reloading**:

```bash
# on the server, in a scratch copy so a bad edit never reaches the live config
mkdir -p /share/tmp/caddy-cand && cp caddy/*.caddy caddy/Caddyfile /share/tmp/caddy-cand/
docker exec -w /share/tmp/caddy-cand caddy \
  caddy validate --adapter caddyfile --config /share/tmp/caddy-cand/Caddyfile
# then, only if it says "Valid configuration":
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Gotcha: a backtick inside a backtick-quoted `respond` body silently ends the
string and the error surfaces hundreds of lines later. `caddy validate` catches
it; a reload without validating takes the site down.

### CalCOFI header / logo

The page header (CalCOFI logo + "CalCOFI ERDDAP", replacing the default NOAA
header) comes from ERDDAP's `messages.xml` `<startBodyHtml5>`. Two `docker-compose.yml`
bind-mounts into the (otherwise ephemeral) webapp dir provide it:

- `content/images/calcofi.svg` → served at `/erddap/images/calcofi.svg`
- `messages.xml` → mounted over the classpath `.../util/messages.xml`

`messages.xml` is a **full copy of the image's default** with only `<startBodyHtml5>`
changed. A `content/erddap/messages.xml` does *not* work in ERDDAP 2.30.0 (it
replaces the default base entirely and is parsed with stricter flags, failing on
`acceptEncodingHtml`), which is why it's mounted over the classpath file instead.
On an ERDDAP image upgrade, re-derive `messages.xml` from the new default and
re-apply the `startBodyHtml5` block.

## PostgreSQL (18 + PostGIS 3.6) — `gis`

`postgis` service in `docker-compose.yml` (settings as `-c` flags there; see the comment block
for the volume history). One database in use:

| db | what | who |
|---|---|---|
| `gis` | legacy 2022 schema (`public`, `dev*`, `prod`) behind tile.calcofi.io / api.calcofi.io | `admin`, `mfrants`, `ro_user` |

Reach it only through an SSH tunnel (port 5432 is bound to 127.0.0.1 and GCP's firewall
blocks it) or from the compose network (`host=postgis`). Upgrade history:
`scripts/pg_upgrade_18.sh` (2026-08-19, dump/restore 17.1→18.6, log in
`/share/logs/pg_upgrade_18.log`; it still names `postgis/init/*.sql`, which are in git history
before the retirement below).

### Retired: the CTD team's `calcofi` database (2026-12-19)

The CTD team said on 2026-12-17 that the multi-user PostgreSQL QA/QC database is not needed,
and on 2026-12-19 it was shut down and removed. It held schemas `ctd` (verbatim scans, the flag
ledger: 575 proposed + 4 withdrawn flags, none ever accepted), `work`, and `release.*` views over
the public release Parquet (read through pg_duckdb), plus the nightly
`scripts/pg_flag_snapshot.sh` export of the ledger to `gs://calcofi-db/qc/ctd/`. Removed from
git: `postgis/init/*.sql` (roles, database, schemas, `ctd.*`, release views) and
`scripts/pg_flag_snapshot.{sh,R}`; the `pg_backups` service now dumps `gis` alone, the weekly
drill defaults to `gis`, and the `calcofi_*` group and service roles were dropped, except the
empty NOLOGIN `calcofi_reader`, which the still-set `duckdb.postgres_role` names until `postgis`
next restarts (see the comment in `docker-compose.yml`). The one-person accounts that
`scripts/add_user.sh` made for it (`users/`) are untouched pending a decision; they now hold
no database privileges.

`gs://calcofi-db/qc/ctd/` keeps its last export (`flag_accepted.parquet` is empty of accepted
flags, so the release ingest is unaffected); nothing refreshes it any more.

**Final dump**, kept in the private bucket (copy-only prefix, never touched by the nightly sync):
`gs://calcofi-backups/postgres/manual/2026-12-19-calcofi-final/` holding `calcofi.dump`
(`pg_dump -Fc`), `globals.sql` (every role, with password hashes), `MD5SUMS.txt` and
`rowcounts.txt`. To restore it (needs the `calcofi-postgis:18-3.6-duckdb` image, because the dump
contains `CREATE EXTENSION pg_duckdb`; about 6 GB restored):

```bash
D=/share/pg_backups/manual/2026-12-19-calcofi-final
sudo mkdir -p $D && docker exec rclone rclone copy \
  gcs-calcofi-sa:calcofi-backups/postgres/manual/2026-12-19-calcofi-final /share/pg_backups/manual/2026-12-19-calcofi-final
(cd $D && md5sum -c MD5SUMS.txt)
# roles first (errors for roles that already exist, e.g. admin, are expected)
docker exec -i postgis psql -U admin -d postgres < $D/globals.sql
docker exec postgis createdb -U admin -O calcofi_admin calcofi
docker exec postgis pg_restore -U admin -d calcofi -j4 $D/calcofi.dump
```

The older nightly `calcofi-*.sql.gz` files in `gs://calcofi-backups/postgres/{daily,weekly,monthly}/`
fall to the 90-day noncurrent-version deletion once removed from the local rotation.

## Users (SSH/SFTP + database accounts) — `users/`

`users/users.csv` + `users/keys/<username>.pub` → `sudo scripts/add_user.sh <username>|--all`
(idempotent) → host login (key-only, group `calcofi`, no sudo), DB role + personal schema +
`~/.pgpass`, pgAdmin account, mirrored `rstudio` account. `scripts/remove_user.sh` locks.
These accounts were created for the CTD team's `calcofi` database, retired 2026-12-19 (see
"Retired" under PostgreSQL); until a decision on them, `add_user.sh` skips the group roles and
schema while that database is absent.
Details in [`users/README.md`](users/README.md). The older "Add user" section below is the
2022 manual procedure (historical).

Shared folder for the CTD team: `/share/data/ctd/{incoming,archive,exports}` (`root:calcofi`,
setgid 2775; `/etc/profile.d/calcofi.sh` sets `umask 002` for members).

## Security posture

Audited 2026-09-08 alongside the outage in [INCIDENTS.md](INCIDENTS.md): every
blob on every ref of all CalCOFI repos, both GCS buckets anonymously, the GitHub
Actions workflows and org commit authorship. **No CalCOFI credential was found
exposed**, and there was no sign of compromise.

What holds the line today:

- **Secrets never enter git.** Every one is referenced (`$PASSWORD`,
  `${ERDDAP_flagKeyKey}`, `${{ secrets.* }}`, `Sys.getenv()`), never literal;
  `.env` is gitignored and has never been committed. Keep it that way — this repo
  is **public**.
- **Secret scanning + push protection** are enabled on all public CalCOFI repos
  (2026-09-08). Push protection refuses a commit containing a recognised
  credential, so a slip is caught before it is published rather than after.
- **`calcofi-admin` is deliberately under-privileged**: object-level GCS only, no
  `compute.*`, no bucket admin. This is why a VM reset needs
  `gcloud auth login bebest@ucsd.edu` (see "Google instance"). Resist the urge to
  widen the service account to make an ops task convenient — that scoping is what
  bounds the blast radius if the key leaks.
- **sshd is key-only** (`PasswordAuthentication no`, `PermitRootLogin no`,
  `KbdInteractiveAuthentication no`). The constant brute-force traffic in the
  journal therefore cannot succeed; it is noise.

Two things that look like gaps and are **deliberate** — check here before
"fixing" either:

- **Port 22 is open to the internet, on purpose.** A source-range allowlist was
  considered and rejected: collaborators SSH/SFTP in from dynamic residential and
  field addresses, so an allowlist locks out the people who need access, and IAP
  tunnelling would break SFTP for them. With key-only auth the exposure is log
  noise. **`fail2ban` is installed** (2026-09-08) as the proportionate
  mitigation — config in [`fail2ban/jail.local`](fail2ban/), 5 failures in 10 min
  → 1 h ban — rather than a firewall rule. If a user reports being locked out,
  check `sudo fail2ban-client get sshd banned` **before** diagnosing it as
  anything else.
- **`gs://calcofi-db` is anonymously listable, and must stay that way.**
  `allUsers` holds `roles/storage.objectViewer`, which bundles
  `storage.objects.list` with `.get`. Downgrading it to
  `roles/storage.legacyObjectReader` would stop bucket enumeration — and would
  **silently break every documented read of every release before v2026.09**,
  which `docs/data-access.qmd` tells users to fetch with an anonymous s3-style
  glob (`read_parquet('s3://calcofi-db/…/obs/**/*.parquet')`); a glob needs
  `list`. `calcofi4r`, `calcofi4py` and `db-query` return that form automatically
  for those versions. The bucket holds only published data — 27,434 objects, none
  secret-shaped — so enumeration costs nothing. If the exposure of the internal
  `ducklake-staging/`, `explore-dev-root/` and `pg/` prefixes ever matters, the
  fix is to **move those prefixes to a private bucket**, not to remove `list`.

## pgAdmin — https://pgadmin.calcofi.io (`dpage/pgadmin4:9.17`, pinned)

Server mode. Accounts are pre-created by `add_user.sh` (internal auth; password = the
person's DB password from `~/.pgpass` until Google sign-in is on). Server **gis (legacy 2022)**
is registered under `ben@ecoquants.com` and *shared*, so everyone sees it and enters their own
role name + password (the **calcofi (CTD QA/QC)** entry went with the database, 2026-12-19).

**Enable Google sign-in (one-time, needs the Cloud Console UI — gcloud cannot create OAuth
clients):**
1. https://console.cloud.google.com/auth/overview?project=ucsd-sio-calcofi → Branding: app
   name "CalCOFI pgAdmin", support email, authorized domain `calcofi.io`. Audience: **External**,
   publishing status **Testing**, add the six emails as test users (so Betty's gmail works and
   nobody else can sign in).
2. Clients → Create client → Web application, name `pgadmin.calcofi.io`, authorized redirect
   URI `https://pgadmin.calcofi.io/oauth2/authorize`. Copy client id + secret.
3. On the server, in `/share/github/CalCOFI/server/.env` add
   `PGADMIN_AUTH_SOURCES=['oauth2','internal']`, `PGADMIN_OAUTH2_CLIENT_ID=…`,
   `PGADMIN_OAUTH2_CLIENT_SECRET=…`, then `docker compose up -d pgadmin`. The login page
   gains a Google button; `OAUTH2_AUTO_CREATE_USER=False` keeps the allow-list (only the
   pre-created emails can get in).
Maintenance: `docker exec pgadmin /venv/bin/python3 /pgadmin4/setup.py get-users|add-user|update-user|dump-servers|load-servers`
(9.17: `update-user` needs `--role`). Config db `/share/pgadmin/pgadmin4.db` (backed up to
`gs://calcofi-backups/pgadmin/` by the nightly ship).

## Database backups (current: → GCS, since 2026-08-19)

Three moving parts, all in this repo. The older "rclone to backup database dumps" and
"Database backups" sections further down are the **Google Drive era** and are kept as
history only — that path failed silently every night from 2025-02-02 (Drive quota) until
it was replaced; do not point anything back at `remote:db_backups`.

| piece | where it runs | what |
|---|---|---|
| `pg_backups` service | container, `@daily` 00:00 UTC | `pg_dump -Z6 --blobs` of each DB in `POSTGRES_DB` → `/share/pg_backups/{daily,weekly,monthly,last}`; **short** local rotation (3 d / 2 w / 2 m — the 200 GB `ssd` is not growing, decision D6) |
| `rclone/backup.sh` | `rclone` container cron, 00:30 UTC | `rclone sync /share/pg_backups → gs://calcofi-backups/postgres` (excludes `last/`, `*-latest` symlinks, `_old`, `_drill`); writes `_status/last_success.json` locally and to the bucket; optional `HEALTHCHECKS_URL` ping |
| `scripts/pg_restore_drill.sh` | host root cron, Sun 03:15 UTC | fetches the newest daily dump **from GCS**, restores into `<db>_drill`, compares table + row counts with live, drops it, writes `_status/last_drill.json` |
| `scripts/backup_status.sh` | host root cron, hourly | folds both status files into `https://file.calcofi.io/status/pg_backup.json` and the `pg_backup.ok` flag that the `CalCOFI/uptime` check **db-backup** watches (200 = healthy, 404 = backup > 36 h or drill > 10 d / failed) |
| `scripts/setup_backup_bucket.sh` | laptop, once | the bucket: private, uniform access, **Object Versioning on**, noncurrent versions deleted after 90 d, monthly/manual/legacy → Nearline at 30 d; `calcofi-admin` SA has objectAdmin on it only |

Bucket layout: `postgres/{daily,weekly,monthly}/` (mirror), `postgres/manual/<date>/`
(pre-upgrade `globals.sql` + `<db>.dump` custom-format), `postgres/legacy-2022/` (the two
2022 `.sql` that used to sit in the *public* `gs://calcofi-db/`), `postgres/legacy-2024/`
(the old `_old/` dumps), `postgres/_status/`, `pgadmin/`.

```bash
# is last night's backup off-site?            (either side)
docker exec rclone rclone cat gcs-calcofi-sa:calcofi-backups/postgres/_status/last_success.json
cat /share/pg_backups/_status/last_success.json
curl -s https://file.calcofi.io/status/pg_backup.json

# run the pieces by hand
docker exec rclone /backup.sh                         # ship now
sudo /share/github/CalCOFI/server/scripts/pg_restore_drill.sh   # prove the off-site copy restores (~10 min for gis)
sudo /share/github/CalCOFI/server/scripts/backup_status.sh

# root crontab lines (sudo crontab -e)
# 15 3 * * 0 /share/github/CalCOFI/server/scripts/pg_restore_drill.sh >> /share/logs/pg_restore_drill.log 2>&1
# 7  * * * * /share/github/CalCOFI/server/scripts/backup_status.sh
```

## Restore database from `.sql.gz` backup

The `pg_backups` container produces gzipped plain-SQL dumps (`.sql.gz`), not
custom-format `.dump` files. Use `gunzip | psql` to restore — **not**
`pg_restore`. The superuser role is `admin`, not `postgres`.

```bash
# Enter the postgis container as root (no need to su)
docker exec -it postgis bash

# Terminate active connections so the database can be dropped
psql -U admin -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'gis' AND pid <> pg_backend_pid();"

# Drop and recreate
dropdb -U admin gis
createdb -U admin gis

# Pre-create roles the dump expects (avoids errors during restore)
psql -U admin -d postgres -c "CREATE ROLE root WITH SUPERUSER LOGIN;"
psql -U admin -d postgres -c "CREATE ROLE mfrants WITH SUPERUSER LOGIN;"
psql -U admin -d postgres -c "CREATE ROLE ro_user WITH LOGIN PASSWORD 'your_ro_password';"

# Restore from the gzipped SQL dump (adjust filename/path as needed)
gunzip -c /share/pg_backups/weekly/gis-202616.sql.gz | psql -U admin -d gis
```

To preview all roles the dump expects before restoring:

```bash
gunzip -c /share/pg_backups/weekly/gis-202616.sql.gz | grep "^CREATE ROLE\|^ALTER ROLE" | head -40
```

### Notes

- The superuser role is `admin` — `postgres` role does not exist in this setup.
- Backups live in `/share/pg_backups/{daily,weekly,monthly}/`.
- `ERROR: role "X" does not exist` during restore means that role needs to be
  created with `psql -U admin -d postgres -c "CREATE ROLE X WITH SUPERUSER LOGIN;"` before restoring.

```sql
CREATE USER ro_user WITH PASSWORD 'your_ro_password';
GRANT CONNECT ON DATABASE gis TO ro_user;
GRANT USAGE ON SCHEMA public TO ro_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO ro_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO ro_user;
ALTER ROLE ro_user WITH PASSWORD 'new_password';

SELECT version();
-- "PostgreSQL 17.1 (Debian 17.1-1.pgdg110+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 10.2.1-6) 10.2.1 20210110, 64-bit"

SELECT PostGIS_Version();
-- "3.5 USE_GEOS=1 USE_PROJ=1 USE_STATS=1"
```

```bash
sudo crontab -u root -l
# 47 11 * * 1-5 /root/backup_db.sh

cat /root/backup_db.sh 
```

```bash
#!/bin/bash

# execute in postgis container the postgres dump of the gis database using a zipped output and date stamp in the filename
docker exec postgis pg_dump -Fc gis -U admin > /share/db_backup/gis_$(date +%Y-%m-%d).dump

# synchronize database backup folder with destination Google Drive folder
rclone sync /share/db_backup remote:db_backup

# remove all files (type f) modified longer than 30 days ago under /share/db_backup
find /share/db_backup -name "*.dump" -type f -mtime +30 -delete
```

```bash
# config on host at ~/.config/rclone/rclone.conf
#                  /share/rclone/rclone.conf
# data on host at ~/data
#                 /share/pg_backups

# login as root
sudo su -

# add a remote interactively
docker run --rm -it \
    --volume /share/rclone:/config/rclone \
    --user $(id -u):$(id -g) \
    rclone/rclone \
    config
```    

## rclone to backup database dumps (HISTORICAL — Google Drive era, replaced 2026-08-19; see "Database backups (current)")

https://rclone.org/install/#docker

https://rclone.org/drive/

https://rclone.org/remote_setup/

Options:
- type: drive
- scope: drive
- service_account_file: /config/rclone/calcofi-ee9f51172ce7.json
- team_drive: 
- root_folder_id: 13pWB5x59WSBR0mr9jJjkx7rri9hlUsMv


```bash
# make sure the config is ok by listing the remotes
sudo su -
docker run --rm \
    --volume /share/rclone:/config/rclone \
    --volume /share:/share \
    --user $(id -u):$(id -g) \
    rclone/rclone \
    sync --dry-run /share/pg_backups remote:db_backups
    
rclone sync --dry-run /share/pg_backups remote:db_backups

git pull
docker stop pg_backups rclone
docker compose up -d --build pg_backups 
docker exec pg_backups env
docker exec pg_backups date
docker exec pg_backups /backup.sh
```

```
Creating dump of gis database from postgis...
Replacing daily backup /backups/daily/gis-20241119.sql.gz file this last backup...
'/backups/daily/gis-20241119.sql.gz' => '/backups/last/gis-20241119-164503.sql.gz'
Replacing weekly backup /backups/weekly/gis-202447.sql.gz file this last backup...
'/backups/weekly/gis-202447.sql.gz' => '/backups/last/gis-20241119-164503.sql.gz'
Replacing monthly backup /backups/monthly/gis-202411.sql.gz file this last backup...
'/backups/monthly/gis-202411.sql.gz' => '/backups/last/gis-20241119-164503.sql.gz'
Point last backup file to this last backup...
'/backups/last/gis-latest.sql.gz' -> 'gis-20241119-164503.sql.gz'
Point latest daily backup to this last backup...
'/backups/daily/gis-latest.sql.gz' -> 'gis-20241119.sql.gz'
Point latest weekly backup to this last backup...
'/backups/weekly/gis-latest.sql.gz' -> 'gis-202447.sql.gz'
Point latest monthly backup to this last backup...
'/backups/monthly/gis-latest.sql.gz' -> 'gis-202411.sql.gz'
Cleaning older files for gis database from postgis...
SQL backup created successfully
```

```bash
ls -latr /share/pg_backups

docker compose up -d --no-deps --build rclone

docker exec -it rclone sh

docker exec -it rclone date
docker exec -it rclone cat /etc/crontabs/root
cat /share/logs/rclone
docker exec -it rclone sh
grep CRON /var/log/syslog
docker exec -it rclone pidof cron
docker exec -it rclone "pstree -apl `pidof cron`"
docker exec -it rclone /backup.sh >> /share/logs/rclone 2>&1

cat /share/logs/rclone
```

```
Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them

    sync -i /share/pg_backups/ remote:db_backups/
    
    
    lsd remote:
    ls remote:projects/calcofi/db_backup
    lsd remote:projects/calcofi
    
    rclone lsd remote:projects/calcofi
    
    
    rclone sync --interactive SOURCE remote:DESTINATION
```
   
```bash
# perform mount inside Docker container, expose result to host
mkdir -p /share/google_drive
# --rm \

docker run -it \
    --volume /share/rclone:/config/rclone \
    --volume /share:/share \
    --volume /share:/data \
    --user $(id -u):$(id -g) \
    rclone/rclone \
    lsd remote:projects/calco
    sh
    modprobe fuse
    mount remote:projects/calcofi /data/google_drive &
ls ~/data/mount
kill %1    
```

- [ ] `rclone` install & configure for db bkups to Gdrive

- [db\_backup - Google Drive](https://drive.google.com/drive/u/0/folders/12Z2J6S9xD1E0BO15O7yqyQBRm2M3LgW5)

- [ ] add groups and users, eg bebest & mfrants

### rclone fix

```bash
docker logs rclone
```

```
...
crond: USER root pid 674 cmd /backup.sh >> /share/logs/rclone 2>&1
```

```bash
docker exec rclone cat /share/logs/rclone
```


```
2025/01/22 16:40:02 NOTICE: last/gis-latest.sql.gz: Can't follow symlink without -L/--copy-links
2025/01/22 16:40:02 NOTICE: weekly/gis-latest.sql.gz: Can't follow symlink without -L/--copy-links
2025/01/22 16:40:02 NOTICE: daily/gis-latest.sql.gz: Can't follow symlink without -L/--copy-links
2025/01/22 16:40:02 NOTICE: monthly/gis-latest.sql.gz: Can't follow symlink without -L/--copy-links
2025/01/22 16:40:02 INFO  : There was nothing to transfer
2025/01/22 16:40:02 INFO  : 
Transferred:   	          0 B / 0 B, -, 0 B/s, ETA -
Checks:                 8 / 8, 100%
Elapsed time:         1.4s
```

```bash
docker logs pg_backups

truncate -s 0 $(docker inspect --format='{{.LogPath}}' rstudio)
docker compose build --no-cache rstudio > rstudio_build_log.txt 2>&1
```

```
2024/11/19 16:37:22 Running version: v0.0.11
2024/11/19 16:37:22 new cron: '39 16 0 * * *'
2024/11/19 16:37:22 Opening port 8000 for health checking
```




## Domain: calcofi.io

* [Google Domains - DNS](https://domains.google.com/registrar/calcofi.io/dns) as bdbest@gmail.com; authorized ben@ecoquants.com

### Setup SubDomains

Type: A; Data: 34.123.152.210; Name:

- 
- api
- tile
- rstudio
- shiny

Type: CNAME, Data: calcofi.io., Name: www.calcofi.io

TODO:
- erddap
- ckan
- geo
- ipt
- www-dev
- drupal

## Virtual machine instance

### Google Cloud VM `shiny-server`

* [VM instances – Compute Engine – calcofi – Google Cloud Platform](https://console.cloud.google.com/compute/instances?project=calcofi) as ben@ecoquants.com

- Name: shiny-server
- Creation time: Jul 6, 2022
- Zone: us-central1-a
- Machine configuration
  - Machine type: **n2-standard-4** (4 vCPU, 16 GB) — *was* e2-medium at creation
- Networking
  - Public DNS PTR Record: calcofi.io.
  - External IP **34.123.163.255**, the reserved static address `shiny-server-ip`,
    so it survives both a reset and a stop/start — DNS does not need touching.
- Storage
  - boot `shiny-server`, **40 GB pd-balanced**, mounted `/`
  - data `ssd`, **200 GB pd-ssd**, mounted `/ssd`

The machine type sets the disk-throughput ceiling, which matters more than it
looks: n2-standard-4 caps around **251.7 MB/s** read, and a flat line at exactly
that value in Cloud Monitoring means the box is stuck against the cap rather than
busy. That is how the 2026-09-08 outage was identified — see
[INCIDENTS.md](INCIDENTS.md).

### Rebuilding the host

Everything that serves traffic is in `docker-compose.yml`, so it comes back with
`docker compose up`. The pieces that run on the **host** are invisible to that
and would be silently lost, so they live in
[`scripts/setup_host.sh`](scripts/setup_host.sh):

```bash
ssh calcofi
cd /share/github/CalCOFI/server && git pull
sudo ./scripts/setup_host.sh
```

It is idempotent, so it is also how you re-assert host config after someone edits
a file on the box instead of in git. Currently covers `fail2ban`; its header
carries the inventory of what else is host-level (root crontab, user accounts,
docker + git) so the next addition has an obvious home. **Run it after creating a
VM from a machine image too** — an image captures whatever was installed when it
was taken, which is not necessarily what git says now.

## Google instance

### browser; OR

* [VM instances – Compute Engine – calcofi – Google Cloud Platform](https://console.cloud.google.com/compute/instances?project=ucsd-sio-calcofi&authuser=3) as bebest@ucsd.edu

* `SSH` buttton

### Terminal

* [Quickstart: Install the Google Cloud CLI  |  Google Cloud CLI Documentation](https://cloud.google.com/sdk/docs/install-sdk)

* [gcloud compute  |  Compute Engine Documentation  |  Google Cloud](https://cloud.google.com/compute/docs/gcloud-compute)


In Terminal on Mac:

```bash
# authenticate ONCE as the calcofi-admin service account (a key never expires, so no
# `gcloud auth login` every few days — on the laptop or on the server); the key lives
# in Drive under private/ and must be copied to the server by hand, never committed
gcloud auth activate-service-account \
  --key-file="$HOME/Library/CloudStorage/GoogleDrive-ben@ecoquants.com/My Drive/private/2026-06-07 ucsd-sio-calcofi_36230b2795e6_calcofi-admin-sa.json"
gcloud config set project ucsd-sio-calcofi
gcloud compute ssh shiny-server
# if a compute command is refused under the service account, that action still needs
# a user: `gcloud config set account bebest@ucsd.edu` (after a one-time `gcloud auth login`)
```

Connected to shiny-server:

```
bebest_ucsd_edu@shiny-server:~$ pwd
/home/bebest_ucsd_edu
```

Or now directly with:

```bash
ssh -i ~/.ssh/google_compute_engine bebest_ucsd_edu@ssh.calcofi.io
```

## Setup permissions on server and rstudio container

```bash
# setup (once) staff to be shared by admin, and default permissions 775
docker exec rstudio gpasswd -a admin staff
docker exec rstudio sh -c "echo 'umask 002' >> /etc/profile"

# override RStudio's default group read only with group read & write
docker exec rstudio sh -c "echo 'Sys.umask('2')\n' >> /usr/local/lib/R/etc/Rprofile.site"
# vs quick fix in Terminal of rstudio.calcofi.io: sudo chmod -R g+w *

# log into rstudio container
docker exec -it rstudio bash

# Add shiny to staff so has permission to install libraries into `/usr/local/lib/R/site-library` and write files
usermod -aG staff shiny

# set primary group to staff
usermod -g staff shiny
#confirm primary group set to staff
id shiny
# uid=998(shiny) gid=50(staff) groups=50(staff)

# setup permissions for group writable
chmod g+w -R /share/github
chgrp -R staff /share/github
```

## Add user (HISTORICAL 2022 manual procedure — use scripts/add_user.sh, see "Users" above)

```bash
# set user and pass
USER=edweber
USER=mfrants
USER=bebest
PASS=secretp@ssHere

# check
echo "USER: $USER; PASS: $PASS"

# delete user
# sudo userdel $USER; groupdel $USER

# add user to host
exit
sudo useradd -m -p $(openssl passwd -crypt $PASS) $USER
sudo usermod -aG sudo $USER

# add user to docker group
sudo usermod -aG docker $USER

# log into rstudio container
docker exec -it rstudio bash

# set user and pass
USER=edweber
USER=mfrants
USER=bebest
PASS=secretp@ssHere

# check
echo "USER: $USER; PASS: $PASS"

# add user inside rstudio docker container from host
useradd -m -p $(openssl passwd -crypt $PASS) $USER
# echo usermod -p "$pass" $USER
# usermod -p $(openssl passwd -crypt $pass) $USER

# setup (every user) primary group to staff
usermod -aG staff $USER
usermod -aG sudo $USER
usermod -aG shiny $USER
usermod -g staff $USER
groups $USER

# setup symbolic links in home dir
ln -s /share                /home/$USER/share
ln -s /share/data           /home/$USER/data
ln -s /share/github         /home/$USER/github
ln -s /srv/shiny-server     /home/$USER/shiny-apps
ln -s /var/log/shiny-server /home/$USER/shiny-logs

# copy over database password 
cp /home/admin/.calcofi_db_pass.txt /home/$USER/.calcofi_db_pass.txt

# check in container
docker exec -it rstudio-shiny bash
cat /etc/passwd
exit
```

### SSH Tunnel connection to postgis DB

* [Secure TCP/IP Connections with SSH Tunnels | PostgreSQL docs](https://www.postgresql.org/docs/current/ssh-tunnels.html)

In order for to connect to the Postgres database as if it were on your local machine by tunneling, you will need:



```bash
ssh \
  -i ~/.ssh/google_compute_engine \
  -L 5432:localhost:5432 bebest_ucsd_edu@ssh.calcofi.io
```

### Cyberduck

* [Transferring files to Linux VMs  |  Compute Engine Documentation  |  Google Cloud](https://cloud.google.com/compute/docs/instances/transfer-files#scp)
* [Firewall – VPC network – calcofi – Google Cloud Platform](https://console.cloud.google.com/networking/firewalls/list?_ga=2.206034068.649621881.1649877354-1246367375.1647519755&project=calcofi)

Created firewall `allow-sftp` on port 22.

<img width="492" alt="image" src="https://user-images.githubusercontent.com/2837257/167685879-d74b5165-da3a-4642-9419-b7ba53123b9e.png">

## `/share`

```bash
sudo mkdir /share
sudo chmod -R 775 /share
ln -s /share ~/share
```

### `/share/github`

```bash
cd /share
sudo mkdir github
sudo chown -R bbest github 
cd github
git clone https://github.com/CalCOFI/server.git 
```

## Test Docker

* [Creating and configuring instances  |  Container-Optimized OS  |  Google Cloud](https://cloud.google.com/container-optimized-os/docs/how-to/create-configure-instance)
* [Install Docker Engine on Ubuntu | Docker Documentation](https://docs.docker.com/engine/install/ubuntu/)

```bash
# Update the apt package index and install packages to allow apt to use a repository over HTTPS
sudo apt-get update

sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Use the following command to set up the stable repository

 echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update the apt package index, and install the latest version of Docker Engine and containerd, or go to the next step to install a specific versio
sudo apt-get update
# install docker, now with docker-compose-plugin
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Verify that Docker Engine is installed correctly by running the hello-world image.
sudo docker run hello-world
```

## Docker with Caddy

* [caddy + rstudio | Rocker Project](https://www.rocker-project.org/use/networking/)

```bash
cd /share/github
# get latest docker-compose files
git clone https://github.com/CalCOFI/server.git
cd server

# set environment variables: echo echo
echo 'PASSWORD=C*******!' > .env

# docker launch as daemon
docker compose up -d

# To rebuild this image you must use:
#   docker compose up --build
```

### Rebuild caddy 

eg after updating caddy/Caddyfile

```bash
docker stop caddy
docker rm caddy
docker compose up -d
docker logs caddy
```

## Database update to Marina's latest

```bash
dropdb -U admin gis
createdb -U admin gis
psql -U admin -d gis --command='CREATE ROLE mfrants WITH SUPERUSER';

cd /share/db_bkup
psql -U admin -d gis --echo-errors < calcofidb_2022-06-14.sql
```

and locally on Mac:

```bash
psql -d gis --command='CREATE ROLE mfrants WITH SUPERUSER'
psql -d gis --command='CREATE ROLE admin WITH SUPERUSER'
psql -d gis --echo-errors < calcofidb.sql
```


Ben restoring from pg_dump

```bash
dropdb gis

createdb gis

dump='/Users/bbest/My Drive/projects/calcofi/db_backup/gis_2022-06-20.dump'
echo $dump

pg_restore --verbose --create --dbname=gis $dump
```


## Database backups (HISTORICAL — host-cron → Google Drive, 2022; replaced 2026-08-19; see "Database backups (current)")

### `rclone`: install and configure 

Installed `rclone` on host instance with:

```bash
apt install rclone
```

Configured with:

```bash
rclone config
```

to look like Google Drive calcofi/private/[rclone_config](https://docs.google.com/document/d/1jhKpTWiEvy8ZdaYyR1oucOuu0v8KXy8AFRsVXCQwGYw/edit) Google Doc.

See `rclone` documentation:

* [Install](https://rclone.org/install/)
* [Usage](https://rclone.org/docs/)
* [Google drive](https://rclone.org/drive/)
* [rclone config](https://rclone.org/commands/rclone_config/)
* [rclone config show](https://rclone.org/commands/rclone_config_show/)
* [rclone sync](https://rclone.org/commands/rclone_sync/)

### `cron`

```bash
# check crontab status

# run 
crontab -e

47 11 * * 1-5 /root/backup_db.sh
```

```
echo "test" > /share/db_backup/test_$(date +%Y-%m-%d).tmp
```

`vi /root/backup_db.sh`:

```bash
#!/bin/bash

# execute in postgis container the postgres dump of the gis database using a zipped output and date stamp in the filename
docker exec postgis pg_dump -Fc gis -U admin > /share/db_backup/gis_$(date +%Y-%m-%d).dump

# synchronize database backup folder with destination Google Drive folder
rclone sync /share/db_backup remote:db_backup

# remove all files (type f) modified longer than 30 days ago under /share/db_backup
find /share/db_backup -name "*.dump" -type f -mtime +30 -delete
```

```bash
chmod +x /root/backup_db.sh 
crontab -e
```

```
# m h  dom mon dow   command
0 0 * * 1-5 /root/backup_db.sh
```

## 🛣️ Roadmap

Marina and Renae are both UCSD staff and we are in the process of defining longer-term maintenance along with any training needed.

There are a four tiers of software ranging from most critical now (1) to ideal someday (4):

1. **Database API**\
The most flexible, secure way to provide the public access to the CalCOFI database is through an application programming interface (API), which can parse input arguments, execute the database query and format the results. You can visit the current prototype at [api.calcofi.io](https://api.calcofi.io/) (source code: [plumber.R](https://github.com/CalCOFI/api/blob/main/plumber.R)). We are currently using the R-based library Plumber ([rplumber.io](https://www.rplumber.io/)) to generate the API, and evaluating whether to migrate to a Python-based API generator like [Flask](https://flask.palletsprojects.com/) given Marina's comfort with Python over R. A Postgresql (version 13.5) database with PostGIS spatial extension (version 3.1) is already running on the calcofiweb server that Marina is administering. The hope here is that we can also host this API on the calcofiweb server, e.g. [api.calcofi.org](http://api.calcofi.org/) (versus the interim instance that I am temporarily hosting at [calcofi.io](http://calcofi.io/)). See [docker-compose.yml](https://github.com/CalCOFI/server/blob/e9d6cb41a298af99424e038adaa6fe26ae16d107/docker-compose.yml#L23-L38) for Docker install using the `rstudio` service.

1. **Spatial API**\
The makers of the PostGIS database have created very lightweight web services with the Go programming language to provide vector tiles with [pg_tileserv](https://github.com/CrunchyData/pg_tileserv) and GeoJSON with [pg_featureserv](https://github.com/CrunchyData/pg_featureserv). Try [tile.calcofi.io](https://tile.calcofi.io/) to see the default vector tile rendering of spatial layers. These services are especially powerful APIs for developing interactive online mapping applications and reports. See [docker-compose.yml](https://github.com/CalCOFI/server/blob/e9d6cb41a298af99424e038adaa6fe26ae16d107/docker-compose.yml#L57-L70) for Docker install of the `pg_tileserv` service.

1. **Apps**\
The [Shiny](https://shiny.rstudio.com/) web framework makes it very easy to create applications to visualize data using [htmlwidgets](http://www.htmlwidgets.org/) and responsive to user inputs and interactions. For instance, check out the app being developed by UCSB undergrads at [shiny.calcofi.io/capstone](https://shiny.calcofi.io/capstone/). The [RStudio Server](https://www.rstudio.com/products/rstudio/#rstudio-server) provides a fully mature IDE for creating and debugging these applications, including installing required R libraries. See [docker-compose.yml](https://github.com/CalCOFI/server/blob/e9d6cb41a298af99424e038adaa6fe26ae16d107/docker-compose.yml#L23-L38) for Docker install of the `rstudio` service.

1. **Portal**\
Eventually, we hope to showcase how CalCOFI datasets interoperate with all the relevant portals for maximizing discovery and use across the marine oceanographic and ecological communities. By installing server node software to slice tabular and gridded datasets with [ERDDAP](https://coastwatch.pfeg.noaa.gov/erddap/index.html) as well as [IPT](https://www.gbif.org/ipt) for biogeographic searches, we can also highlight full metadata and all endpoints for a given dataset with [CKAN](https://ckan.org/). Links to the [IOOS](https://ioos.noaa.gov/) curated Docker instances and recipes for spinning these services up have been added to [github.com/CalCOFI/server/issues](https://github.com/CalCOFI/server/issues).

## Rebuild with Marina 2022-07-06

### Creat Virtual Machine

Create Virtual Machine (VM) Instance on Google Cloud Console.

```
gcloud compute instances create shiny-server --project=ucsd-sio-calcofi --zone=us-central1-a --machine-type=e2-standard-2 --network-interface=network-tier=PREMIUM,subnet=default --maintenance-policy=MIGRATE --provisioning-model=STANDARD --service-account=199066946721-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --tags=http-server,https-server --create-disk=auto-delete=yes,boot=yes,device-name=shiny-server,image=projects/debian-cloud/global/images/debian-11-bullseye-v20220621,mode=rw,size=40,type=projects/ucsd-sio-calcofi/zones/us-central1-a/diskTypes/pd-balanced --no-shielded-secure-boot --shielded-vtpm --shielded-integrity-monitoring --reservation-affinity=any
```

### Install docker & git

```bash
# check version of Linux
uname -a
# Linux shiny-server 5.10.0-15-cloud-amd64 #1 SMP Debian 5.10.120-1 (2022-06-09) x86_64 GNU/Linux

# install git
sudo apt update
sudo apt install git
git --version
# git version 2.30.2

# install docker per https://docs.docker.com/engine/install/debian/
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### Launch docker instance

Setup folders:
- `/share` for sharing across docker containers and host machine
- `/share/github` for storing Github repositories
- `/share/github` for storing Github repositories

```bash
sudo mkdir /share
sudo mkdir /share/github

# permissions before 
ls -la
# drwxr-xr-x  2 root root 4096 Jul  6 16:37 github

# check groups
sudo groups bebest
# bebest adm dip video plugdev google-sudoers
sudo groups mfrants
# mfrants adm dip video plugdev

# change group writable
sudo chmod g+w /share/github
sudo chgrp adm /share/github

# permissions after
ls -la
# drwxrwxr-x  2 root adm  4096 Jul  6 16:37 github

# get repo with docker configs:
cd /share/github
git clone https://github.com/CalCOFI/server.git

cd /share/github/CalCOFI/server

# set env variable for password
echo 'PASSWORD=*secrethere*' > .env

sudo docker compose up -d

sudo docker ps -a
```

## DNS

* [Reserving a static external IP address | Compute Engine Documentation | Google Cloud](https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address#:~:text=To%20reserve%20a%20static%20external,used%20with%20global%20load%20balancers.)

```
POST https://www.googleapis.com/compute/v1/projects/ucsd-sio-calcofi/regions/us-central1/addresses
{
  "description": "IP address for Shiny & Postgres server",
  "name": "shiny-server-ip",
  "networkTier": "PREMIUM",
  "region": "projects/ucsd-sio-calcofi/regions/us-central1"
}
```

- Permanent IP: 34.123.163.255

* [Google Domains - DNS](https://domains.google.com/registrar/calcofi.io/dns)


## Setup SSH access

* [Quickstart: Install the Google Cloud CLI | Google Cloud CLI Documentation](https://cloud.google.com/sdk/docs/install-sdk)

```bash
gcloud init
```

Ben's configuration

```
Settings from your current configuration [default] are:
compute:
  region: us-central1
  zone: us-central1-a
core:
  account: bebest@ucsd.edu
  disable_usage_reporting: 'False'
  project: ucsd-sio-calcofi
```

Add the keys per:

1. [Create SSH keys | Compute Engine Documentation | Google Cloud](https://cloud.google.com/compute/docs/connect/create-ssh-keys)
2. [Add SSH keys to VMs | Compute Engine Documentation | Google Cloud](https://cloud.google.com/compute/docs/connect/add-ssh-keys#os-login)

First, create the local key:

```bash
# ssh-keygen -t rsa -f ~/.ssh/KEY_FILENAME -C USERNAME -b 2048
ssh-keygen -t rsa -f ~/.ssh/calcofi.io_bebest_key -C bebest -b 2048
```


```bash
# gcloud compute os-login ssh-keys add \
#    --key-file=KEY_FILE_PATH \
#    --project=PROJECT \
#    --ttl=EXPIRE_TIME
gcloud compute os-login ssh-keys add \
    --key-file=/Users/bbest/.ssh/calcofi.io_bebest_key.pub \
    --project=ucsd-sio-calcofi \
    --ttl=365d
```

- [Step 1: Enable or disable OS Login](https://cloud.google.com/compute/docs/oslogin/set-up-oslogin#enable_oslogin)

```
ssh -i /Users/bbest/.ssh/calcofi.io_bebest_key bebest@ssh.calcofi.io
```

...

## 2022-07-12 BB

### Restore database from bkup dump

After spinning up a fresh postgis instance from the docker-compose.yml (`sudo docker compose up -d`), we restore from the latest `gis_YYYY-MM-DD.dump` in [db_backup - Google Drive](https://drive.google.com/drive/u/0/folders/12Z2J6S9xD1E0BO15O7yqyQBRm2M3LgW5).

From [rstudio.calcofi.io](https://rstudio.calcofi.io), in Files pane, uploaded the following db dump from [db_backup - Google Drive](https://drive.google.com/drive/u/0/folders/12Z2J6S9xD1E0BO15O7yqyQBRm2M3LgW5):

```
/share/data/gis_2022-07-12.dump
```

From [VM instances – Compute Engine – ucsd-sio-calcofi – Google Cloud console](https://console.cloud.google.com/compute/instances?project=ucsd-sio-calcofi), SSH console:

Then restored 
Ben restoring from pg_dump

```bash
# execute bash with interactive terminal on host postgis
# this will give access to psql, createdb and all other postgres-related commands
sudo docker exec -it postgis bash

# recreate fresh database
dropdb -U admin gis
createdb -U admin gis

# create roles for mfrants and root
psql -U admin -d gis --command='CREATE ROLE mfrants WITH SUPERUSER LOGIN';
psql -U admin -d gis --command='ALTER ROLE mfrants WITH LOGIN;'
psql -U admin -d gis --command='CREATE ROLE root WITH SUPERUSER LOGIN';
psql -U admin -d gis --command='ALTER ROLE root WITH LOGIN;'


# restore from dump
pg_restore --verbose --create --dbname=gis '/share/data/gis_2022-07-12.dump'
```

### add db password, git repos

From [rstudio.calcofi.io](https://rstudio.calcofi.io), in Terminal pane as user admin...

Paste contents of [admin@db.calcofi.io_pass.txt](https://drive.google.com/file/d/1G-qphDLhWuBGqJyrmEHwGrKodM8hdEz4/view?usp=sharing) into `/share/.calcofi_db_pass.txt`

```bash
# write password to file
echo 'secret' > /share/.calcofi_db_pass.txt

# symbolic link for user shiny so apps find passwords
sudo ln -s /share/.calcofi_db_pass.txt /home/shiny/.calcofi_db_pass.txt
```

```bash
# change to home directory, ie /home/admin
cd ~

# symbolic link db password from home drive
ln -s /share/.calcofi_db_pass.txt ~/.calcofi_db_pass.txt

# create symbolic links from home dir for easier navigation
ln -s /share                share
ln -s /share/github         github
ln -s /srv/shiny-server     shiny-apps
ln -s /var/log/shiny-server shiny-logs

# get Github repos (clones are nested under the org dir: /share/github/CalCOFI/<repo>)
sudo chown -R admin /share
mkdir -p /share/github/CalCOFI
cd /share/github/CalCOFI
git clone https://github.com/CalCOFI/api.git
git clone https://github.com/CalCOFI/apps.git
git clone https://github.com/CalCOFI/scripts.git
git clone https://github.com/CalCOFI/capstone.git
git clone https://github.com/CalCOFI/calcofi4r.git
```

From [rstudio.calcofi.io](https://rstudio.calcofi.io)...

Open `/share/github/CalCOFI/apps/oceano/libs/db.R` and Source all followed by `dbListTables(con)` into Console to test database connection.

### get api.calcofi.io up

Get [api.calcofi.io](https://api.calcofi.io) up and running. From [rstudio.calcofi.io](https://rstudio.calcofi.io), File -> Open Project... `/share/github/CalCOFI/api/api.Rproj`. Open `README.md`, and install `pm2` per instructions.

### setup git

```bash
git config --global user.email "ben@ecoquants.com"
git config --global user.name "Ben Best"
```

### get oceano app up

Open `/share/github/CalCOFI/apps/oceano/global.R` and run lines there similar to the following to install custom calcofi4r R package and any other missing R packages:

```r
devtools::install_local("/share/github/CalCOFI/calcofi4r")

librarian::shelf(
  calcofi/calcofi4r,
  digest, dygraphs, glue, geojsonio, here, httr2, leaflet, leaflet.extras, 
  raster, readr, sf, shiny)
```

With `/share/github/CalCOFI/apps/oceano/global.R` open in the Source pane, click the **Run App** button to test app.

### turn on app links

`/srv/shiny-server` is **not on the host** — it is the `shiny_apps` Docker named
volume, mounted only into the `rstudio` container (see `docker-compose.yml`).
`/share` is bind-mounted into that same container, so the symlink *targets*
resolve there and R (for `prep_db.R`) is available. Run these **inside the
container** — from the RStudio terminal at
[rstudio.calcofi.io](https://rstudio.calcofi.io), or from the host with
`docker exec -it rstudio bash` (which runs as root; prefix `sudo` only if the
RStudio-terminal user lacks write on the volume). `ln -sfn` is idempotent, so
re-running is safe.

```bash
cd /srv/shiny-server

# static apps (source only — no local db)
ln -sfn /share/github/CalCOFI/apps/oceano            oceano
ln -sfn /share/github/CalCOFI/apps/dashboard         dashboard
ln -sfn /share/github/CalCOFI/capstone/scripts/shiny capstone

# data-backed apps: build their local DuckDB with prep_db.R BEFORE symlinking
# (they read release/ingest parquet from public GCS over HTTPS — no creds).
# re-run `Rscript prep_db.R TRUE` after each release_database.qmd to refresh.
( cd /share/github/CalCOFI/apps/ctd-viz       && Rscript prep_db.R )   # -> /share/data/ctd-viz/
( cd /share/github/CalCOFI/apps/db-viz-cruise && Rscript prep_db.R )   # -> /share/data/db-viz-cruise/
ln -sfn /share/github/CalCOFI/apps/ctd-viz       ctd-viz
ln -sfn /share/github/CalCOFI/apps/db-viz-cruise db-viz-cruise   # -> app.calcofi.io/db-viz-cruise/
ln -sfn /share/github/CalCOFI/apps/db-viz-cruise datacheck       # back-compat: old /datacheck/ URL

# db-viz-hex (formerly int-app) — the Shiny app is the repo's app/ subdir
ln -sfn /share/github/CalCOFI/db-viz-hex/app     db-viz-hex      # -> app.calcofi.io/db-viz-hex/
ln -sfn /share/github/CalCOFI/db-viz-hex/app     int             # back-compat: old /int/ URL
```

### turn on static apps (`static.calcofi.io`)

Static web apps (prebuilt HTML/JS/JSON — no server backend) are the static
parallel to the Shiny apps: symlink each app's built dir under `/share/static/`
and it serves at `https://static.calcofi.io/<app>/` (Caddy `file_server`, see
`caddy/Caddyfile`). Useful for hosting a **branch preview** without touching the
GitHub Pages production site. The apps use relative asset paths, so no per-app
base-URL config is needed.

```bash
sudo mkdir -p /share/static
# e.g. the station data portal (a feature branch clone)
git clone -b feat/integrated-db-coverage \
  https://github.com/CalCOFI/2026-ucsb-station-data-portal.git \
  /share/github/CalCOFI/2026-ucsb-station-data-portal
sudo ln -sfn /share/github/CalCOFI/2026-ucsb-station-data-portal/public \
  /share/static/db-viz-stations           # -> static.calcofi.io/db-viz-stations/
# DNS: point static.calcofi.io -> host IP (Caddy auto-provisions TLS), then reload:
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

### turn on tile.calcofi.io

Now that database is populated, SSH into host and rerun to get tile container started.

```bash
# docker (re)launch as daemon
docker compose up -d
```

## setup PostgREST

- create read only user:

```sql
CREATE USER ro_user WITH PASSWORD 'your_password';
GRANT CONNECT ON DATABASE gis TO ro_user;
GRANT USAGE ON SCHEMA public TO ro_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO ro_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO ro_user;
ALTER ROLE ro_user WITH PASSWORD 'new_password';
```

## Added disk `ssd` [@bebest 2024-11-15]

Since ran out of room on server, added second 100 GB disk called `ssd` to `shiny-server` in the Google Cloud Console.

- [Create a new Persistent Disk volume | Compute Engine Documentation | Google Cloud](https://cloud.google.com/compute/docs/disks/add-persistent-disk)
- [Format and mount a non-boot disk on a Linux VM | Compute Engine Documentation | Google Cloud](https://cloud.google.com/compute/docs/disks/format-mount-disk-linux)


```bash
# show device names
ls -l /dev/disk/by-id/google-*
```

```
lrwxrwxrwx 1 root root  9 Sep  1 06:35 /dev/disk/by-id/google-shiny-server -> ../../sda
lrwxrwxrwx 1 root root 10 Sep  1 06:35 /dev/disk/by-id/google-shiny-server-part1 -> ../../sda1
lrwxrwxrwx 1 root root 11 Sep  1 06:35 /dev/disk/by-id/google-shiny-server-part14 -> ../../sda14
lrwxrwxrwx 1 root root 11 Sep  1 06:35 /dev/disk/by-id/google-shiny-server-part15 -> ../../sda15
lrwxrwxrwx 1 root root  9 Nov 15 20:12 /dev/disk/by-id/google-ssd -> ../../sdb
```

```bash
# format new disk
sudo mkfs.ext4 -m 0 -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/disk/by-id/google-ssd

# create dir as mount point
sudo mkdir -p /ssd

# mount disk to dir
sudo mount -o discard,defaults /dev/disk/by-id/google-ssd /ssd

# configure permissions
sudo chmod a+w /ssd


# Configure automatic mounting on VM restart ----

# backup fstab
sudo cp /etc/fstab /etc/fstab.backup

# list the UUID for the disk
sudo blkid /dev/disk/by-id/google-ssd
```

```
/dev/disk/by-id/google-ssd: UUID="60d94214-11c6-4d05-9c26-41e81a81e2fa" BLOCK_SIZE="4096" TYPE="ext4"
```

```bash
# add to fstab
echo 'UUID=60d94214-11c6-4d05-9c26-41e81a81e2fa /ssd ext4 discard,defaults,nofail 0 2' | sudo tee -a /etc/fstab
cat /etc/fstab
```

```
# /etc/fstab: static file system information
UUID=148ccc9b-f935-4a9a-8353-1a3f5f9c9d0f / ext4 rw,discard,errors=remount-ro,x-systemd.growfs 0 1
UUID=D516-7559 /boot/efi vfat defaults 0 0
UUID=60d94214-11c6-4d05-9c26-41e81a81e2fa /ssd ext4 discard,defaults,nofail 0 2
```

### Move `/share` and `/var/lib/docker` to `/ssd/docker`

Extra disk added because we ran out of disk trying to upgrade docker images per:

- [How to update existing images with docker-compose? - Stack Overflow](https://stackoverflow.com/questions/49316462/how-to-update-existing-images-with-docker-compose)

```bash
# before: disk free, human readable units
df -h
```

```
Filesystem      Size  Used Avail Use% Mounted on
udev            3.9G     0  3.9G   0% /dev
tmpfs           796M  1.1M  795M   1% /run
/dev/sda1        40G   38G     0 100% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/sda15      124M   11M  114M   9% /boot/efi
tmpfs           796M     0  796M   0% /run/user/1320671979
```

Note: `/` has `0` available space.

So let's use symbolic link in new location after moving contents. Stop and start with 
docker compose. Note that per our [docker-compose.yml](https://github.com/CalCOFI/server/blob/b810a07ce3a6ca4428f7b522f84681341f6d6e55/docker-compose.yml#L48), the database is in the
Docker volume `postgis_data`.

```bash
# stop docker compose
docker compose down

# move contents
sudo mv /var/lib/docker /ssd/docker
sudo mv /share /ssd/share

# create symbolic links
sudo ln -s /ssd/docker /var/lib/docker
sudo ln -s /ssd/share /share
```

```bash
# after: disk free, human readable units
df -h
```

```
Filesystem      Size  Used Avail Use% Mounted on
udev            3.9G     0  3.9G   0% /dev
tmpfs           796M  468K  796M   1% /run
/dev/sda1        40G  8.8G   29G  24% /
tmpfs           3.9G     0  3.9G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/sda15      124M   11M  114M   9% /boot/efi
tmpfs           796M     0  796M   0% /run/user/1320671979
/dev/sdb         98G   27G   72G  28% /ssd
```

Note: `/` now has `29G` available space and the new disk mounted at `/ssd` has `72G` available.

If we were only restarting docker, we'd use:

```bash
# start docker compose (if only restarting)
docker compose up -d
```

But we're not just restarting, we're upgrading images, per:

- [How to update existing images with docker-compose? - Stack Overflow](https://stackoverflow.com/questions/49316462/how-to-update-existing-images-with-docker-compose)

So instead, running:

```bash
# change dir to local git clone of https://github.com/CalCOFI/server
cd /share/github/CalCOFI/server

# confirm .env file present (not on Github) with variables set for PASSWORD and ROPASS
cat .env

# pull latest images
docker compose pull
docker compose up --force-recreate --build -d
docker image prune -f
```

```bash
