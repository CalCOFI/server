# Incidents

Post-mortems for `shiny-server` outages, newest first. One section per incident:
what broke, the evidence that proved it, what changed so it cannot recur silently.

Operational how-to lives in [README.md](README.md); this file is the record of
what went wrong and why the guards exist. When you add a guard because of an
outage, write the outage down here and point at it from the code comment — a
rule whose reason is only in someone's memory gets removed by the next person.

---

## 2026-09-08 — one HTTP request wedged the whole VM for 5 h 40 m

**Impact.** Every service on `shiny-server` was unreachable 03:35–09:17 UTC:
all Shiny apps, ERDDAP, `storage.calcofi.io`, `file.calcofi.io`, pgAdmin, the
tile server. 13 Upptime issues (#93–#106). No data was lost or corrupted.

### What happened

At 03:27:03 UTC a crawler asked for a whole table with no query string:

```
03:27:03   status=0   dur=24.9s   bytes=0   client 57.141.4.40
           /erddap/tabledap/calcofi_ctd-cast_full.json
```

`tabledap/{dataset}.json` with no query string means "serialise the entire
dataset", and `calcofi_ctd-cast_full` is the largest one we publish. The client
disconnected after 24.9 s — that is what Caddy's `status=0, 0 bytes` records —
but **ERDDAP does not cancel the underlying query when the client goes away**,
so it kept building the response for nobody.

It was not a flood: 12 requests reached ERDDAP in the 25 minutes around it. The
same crawler (Meta range `57.141.4.x`, presenting a spoofed Mac-browser
User-Agent) had been walking the catalogue pulling progressively larger bare
`.json` dumps — `cce-lter_zooscan.json`, `cce-lter_picoplankton-bacteria.json`,
`swfsc_cufes.json` (5.6 MB in 4.7 s) — and then reached the big one.

### Why the machine never recovered on its own

| | 03:24 UTC | 03:34 → 09:16 (5 h 40 m) |
|---|---|---|
| Disk read  | 0.1 MB/s | **251.7 MB/s, perfectly flat** |
| Disk write | 0.4 MB/s | **0.0 MB/s** |
| CPU        | 6.8 %    | 42 % → **99.7 %** |

A dead-flat 251.7 MB/s is not a workload, it is a ceiling — the n2-standard-4
read cap. The box read roughly 5 TB off a 200 GB disk, i.e. the same data over
and over, while writing nothing.

There was **no OOM kill and no kernel panic**, which is the counter-intuitive
part and the reason it could not self-heal. The working set was file-backed
(mmap'd) rather than anonymous memory. File-backed pages are *reclaimable*, so
the kernel never declared out-of-memory — it evicted and re-read them forever.
That is page-cache thrashing without swap: a stable, self-sustaining state that
the OOM killer, by design, will never break. Only a reset clears it.

Userspace was starved so completely that `dockerd` was flushing log lines two
hours late and `journald` stopped writing at 03:27:03 — the exact second of the
request.

**The symptom to recognise:** TCP connected on 22/80/443 (the kernel was
healthy and answering SYNs) while `ssh` timed out "during banner exchange" and
TLS never completed. *Ports open but nothing answers* means a wedged host, not
a down host and not a firewall problem.

### Diagnosing a repeat

In this order — each step is off-box until the last, so it works while the
server is unreachable:

1. `nc -G 10 -vz <ip> 22 443` — if TCP connects but `ssh` hangs at the banner,
   the host is wedged, not down. Skip firewall theories.
2. Upptime issues in [`CalCOFI/uptime`](https://github.com/CalCOFI/uptime/issues)
   pin the cascade start to the minute, and the order tells you which service
   noticed first (not necessarily which one broke).
3. `gs://calcofi-backups/postgres/_status/last_success.json` and the newest
   `gs://calcofi-db/qc/ctd/flag_meta.json` prove how late the box was healthy —
   these are written by cron jobs from the box itself, so their timestamps
   bracket the failure without touching it.
4. Cloud Monitoring `compute.googleapis.com/instance/disk/read_bytes_count`
   (`ALIGN_RATE`, 600 s) — a flat line at a round number is a throttle ceiling,
   which means "stuck", not "busy".
5. `gcloud compute instances get-serial-port-output shiny-server` — the
   10-minute `OSConfigAgent` heartbeat stopping is the clearest marker of when
   userspace died. **Grab this before the reset.**
6. After recovery, `/share/logs/caddy/erddap.log` (JSON, one object per line)
   names the request. A `status: 0` with a long `duration` is a client that
   gave up on something the server is still doing.

`calcofi-admin` has **no `compute.*` permissions**, so the serial console and
the reset need a user account: `gcloud auth login bebest@ucsd.edu`, then
`gcloud compute instances reset shiny-server --zone=us-central1-a`. Set the
account back to `calcofi-admin@…` afterwards (see README, "Google instance").
The external IP is the reserved static `shiny-server-ip`, so it survives both a
reset and a stop/start.

### Fixes applied 2026-09-08

- **Enforced guard in [`caddy/Caddyfile`](caddy/Caddyfile)** — the `@bulk_data`
  matcher refuses `tabledap`/`griddap` data-format requests that carry no query
  string, with a 403 explaining how to constrain the query and pointing at the
  release Parquet. Anchored with `$` so the metadata siblings (`.das`, `.dds`,
  `.fgdc`, `.iso19115`, `.html`, `.graph`, `.subset`, `.ncHeader`,
  `.nccsvMetadata`) still pass. **Deliberately no User-Agent exemption**: the
  agent that took the server down was a spoofed browser, so any UA-based carve-out
  would have let it straight through. No CalCOFI consumer requests a bare dump —
  they all link the `.html` pages — so nothing of ours is affected.
- **`robots.txt` now names the bulk scrapers and AI-training crawlers** with
  `Disallow: /`, while search engines keep falling through to the wildcard rules
  so the catalogue stays findable. This only reduces well-behaved noise:
  robots.txt is advisory and already disallowed `*.json*` before the outage, and
  this crawler ignored it. **The Caddy matcher is the control that actually
  holds; robots.txt is a courtesy.**

### Known gaps (not fixed by the above)

- A **constrained but still enormous** query (`.json?depth_m>=0`) can reproduce
  this. The guard raises the bar, it does not close the class. The real fix is a
  server-side cap on response size or duration inside ERDDAP, plus request
  concurrency limits — Caddy cannot cancel work ERDDAP has already started.
- **A bigger VM would not have prevented it**, only delayed it: the request is
  unbounded, so more RAM means a longer fall. Resizing was considered and
  deliberately not done.
- Stock `caddy:latest` has no rate-limiting module. Per-IP limits would need a
  custom image (`caddy-ratelimit`), which is a heavier change than this warranted.

## 2026-11-16 to 2026-11-17: repeated whole-server stalls, data disk 93% full

### What happened

- Four stalls in two days (first seen 2026-11-16 ~20:05 UTC; last 2026-11-17
  ~19:20 UTC, ten minutes after a reset). Each time load average climbed past
  60, every site timed out, SSH closed connections, and only a VM reset
  recovered it.
- Memory was not the cause: no OOM in the serial log, memory and I/O pressure
  near zero during the stalls.

### Cause (as far as the evidence goes; not reproduced)

- The serial console shows the same kernel trace in every boot that stalled: a
  write stuck in the ext4 block allocator (`ext4_writepages` →
  `ext4_mb_regular_allocator` → `ext4_mb_load_buddy_gfp`), after which
  `systemd-journald` could not be killed and everything writing to disk hung.
- `/ssd` (the 200 GB `pd-ssd` data disk, holding `/ssd/docker` and
  `/ssd/share`) was 93% full with 14 GB free. Mount option `stripe=0`, so the
  known `stripe` allocator bug does not apply. Kernel `6.1.0-55-cloud-amd64`.
- Root disk (40 GB `pd-balanced`) was 53% full and not involved.

### What changed (2026-11-17 ~20:05 UTC)

- Disk `ssd` grown from 200 GB to 300 GB, then `resize2fs` online.
- `docker builder prune -af` (16.3 GB) and `docker image prune -af` (24.6 GB).
- `/ssd` after: 151 GB used of 295 GB (52%).

### Known gaps

- The device letters for the two disks swap between boots (`/ssd` was
  `/dev/sda`, then `/dev/sdb`); `/etc/fstab` uses UUIDs so mounts are fine, but
  scripts must not hard-code the letter.
- Nothing alerts on disk fill. `/ssd/docker` volumes hold 17.6 GB that no
  container uses, and `/ssd/share/data` (50 GB), `/ssd/share/github` (29 GB)
  and `/ssd/share/pg_backups` (20 GB) have not been reviewed.
- An earlier `sudo journalctl` query during the second stall hung and may have
  made it worse; avoid heavy reads on a host that is already stalling.

### Correction, 2026-11-26: the cause was the kernel, not the full disk

- The stalls continued at 52% full (2026-11-17 ~23:15 UTC), so freeing space
  was not the fix.
- `linux-image-6.1.0-55-cloud-amd64` (6.1.192-1) was installed by the patch job
  on 2026-11-16 06:16 UTC; every boot from 2026-11-16 20:53 through 2026-11-18
  ran it and stalled with the ext4 allocator trace.
- Since 2026-11-18 21:56 UTC the server boots `6.1.0-52-cloud-amd64`
  (6.1.180-1): `GRUB_DEFAULT` in `/etc/default/grub` names it, and
  `linux-image-6.1.0-55-cloud-amd64` and `linux-image-cloud-amd64` are on apt
  hold. It then ran eight days with no allocator trace in the kernel log, until
  a manual reset on 2026-11-26 17:26 UTC (not caused by a stall).
- Still to do: lift the hold only for a kernel newer than 6.1.192-1, and test
  it with a planned reboot. 6.1.0-53 and -54 were removed, so -52 is the only
  fallback on disk.
