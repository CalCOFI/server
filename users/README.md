# Server user accounts

> **The `calcofi` database these accounts were created for was retired on 2026-12-19** (README
> "Retired: the CTD team's calcofi database"). Its group roles `calcofi_*` (all but the empty
> `calcofi_reader`, kept for a postgis setting) and the per-person schemas are gone with it; while the database is absent, `add_user.sh` creates or keeps only
> the plain login role (no group roles, no schema). Whether the accounts themselves are
> removed is undecided, so `users.csv`, `add_user.sh` and `remove_user.sh` stay as they are;
> the text below describes how the accounts were set up.

`users.csv` is the registry; `keys/<username>.pub` holds each person's SSH **public** key
(public keys are safe in git — never commit a private key). `scripts/add_user.sh` turns a
row into: a host login (SSH/SFTP, key-only), membership of group `calcofi` (shared
`/share/data/ctd`), a PostgreSQL login role with the group roles
listed in `pg_roles`, a personal schema, `~/.pgpass` on the server holding the generated DB
password, the same password on their pgAdmin account (until Google sign-in is enabled), and —
when `rstudio=yes` — the mirrored account inside the `rstudio` container so
rstudio.calcofi.io works with `host = "postgis"` and no tunnel.

| column | meaning |
|---|---|
| `username` | local-part of their `@ucsd.edu` email (`bthuang`, not the `bhuang0022` of an older gmail); also the DB role name and the personal schema |
| `uid` | fixed, so host and container agree on file ownership under `/share` (1001–1003 are Marina/Ed/Ben from 2022; OS Login users have huge uids) |
| `pg_roles` | semicolon list of group roles: `calcofi_writer` (scratch + propose flags), `calcofi_curator` (+ accept/reject), `calcofi_admin` (Ben) |
| `rstudio` | `yes` = also create the account inside the rstudio container (remember to add the row to `rstudio/users.csv` so an image rebuild recreates it) |

```bash
# on the server (sudo):
sudo /share/github/CalCOFI/server/scripts/add_user.sh --dry-run rswalethorp
sudo /share/github/CalCOFI/server/scripts/add_user.sh rswalethorp
sudo /share/github/CalCOFI/server/scripts/add_user.sh --all          # every row, idempotent
sudo /share/github/CalCOFI/server/scripts/remove_user.sh kdvogel     # lock (never deletes data)
```

How the secret reaches the person without email: they SSH in and `cat ~/.pgpass` — the
last field is their database password. They copy that line into their laptop's `~/.pgpass`
(Windows: `%APPDATA%\postgresql\pgpass.conf`) and everything (psql, R, Python, DuckDB,
pgAdmin desktop) authenticates without ever typing it. `psql -c '\password'` rotates it.
User-facing instructions: https://calcofi.io/docs/server-access.html

**After an `rstudio` image rebuild**: `rstudio/add_users.sh` recreates the container users at
build time with the shared `.env PASSWORD` and no `.pgpass`. Re-run
`sudo scripts/add_user.sh --all` afterwards — it is idempotent and (re)sets each container
account's RStudio password and `~/.pgpass` from the host copy.
