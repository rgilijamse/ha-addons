# Trivy watch

Scans every image a running container on this host uses, once a day, with
[Trivy](https://trivy.dev), and reports to a Microsoft Teams channel, an [ntfy](https://ntfy.sh)
server, or both:

- **Daily, only known exploited vulnerabilities.** A fixable HIGH or CRITICAL finding whose CVE
  is on [CISA's Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
  list, sent once per finding. Someone is using it, so for an add-on reachable from outside,
  stopping it until a fixed version is out is worth considering.
- **A weekly digest** of what needs a decision: images still carrying a fixable finding 30 days
  after it first showed up (one line per image), images built more than 60 days ago or on an
  end-of-life OS (an image without a build date doesn't count), exceptions due for review, totals, and whether a newer Trivy is out.
- **Optionally, everything to InfluxDB** after every run: each finding, each image, each exception
  and the run itself (whether it worked), for a dashboard and alert rules in Grafana. With alerts
  there, the digest can be turned off (**Digest day** 0) and an alert on missing results can take
  over from the healthchecks.io check.

Most findings in add-on images can only be fixed by the add-on's maintainer, so a new finding on
its own means "update the add-on when a new version is out", which needs no message. One that is
still there a month later means the maintainer isn't shipping the fix, or the add-on isn't being
updated. Every new finding is logged as `NEW` and every one that disappeared as `RESOLVED`, so the
add-on log is the history.

The scan logic is `trivy-watch.sh`, copied unchanged from the setup that scans other Docker hosts.
The add-on only wraps it.

## What the scanner can and can't do

Trivy needs to read every image, so this add-on needs Docker access. It gets it the same way
[Komodo Periphery (read-only)](https://github.com/rgilijamse/ha-addons/tree/main/komodo-periphery)
does: through a proxy inside the add-on that
allows six read calls and refuses everything else with a 403.

- **Allowed:** list running containers, inspect a container (with its environment replaced by a
  `REDACTED=...` marker, since Supervisor puts a `SUPERVISOR_TOKEN` in every add-on's
  environment), and inspect, read the history of and **export an image by its ID**.
- **Refused:** everything else. No starting, stopping or creating containers, no exec or attach,
  no copying files out of containers, no images by name.

An image export is a full copy of that image's filesystem, so the scanner *can* read everything
an image contains. It can't read an add-on's configuration or data: those live in volumes, not in
the image.

Trivy and the scan script run as an unprivileged user that can reach only the proxy, with no
capabilities and with only the settings below in their environment. The add-on checks on every
start that this user can't open the real Docker socket, and refuses to run if it can.

**What leaves the host:** known exploited findings and the digest to your Teams webhook and/or ntfy
server, a start, success or
failure ping per scan to your healthchecks.io check, and Trivy's own downloads of its
vulnerability database (from `mirror.gcr.io`), of the latest release number (from GitHub) and of
CISA's list of known exploited vulnerabilities (from `www.cisa.gov`).
Nothing listens on this host.

## Requirements

- **Protection mode off.** The add-on needs `docker_api` access, which Supervisor only grants
  with protection mode off. The add-on's startup script and the proxy run as root and can still
  reach the real socket; Trivy and the scan script cannot. Weigh that before installing.
- About **3 GB of free disk** for Trivy's database (2 GB and growing) and cache, plus room for one image at a time:
  when an image has a layer Trivy hasn't seen yet, Docker exports the whole image as a temporary
  file (several GB for a large add-on such as Frigate). The database, cache and temporary files are
  left out of Home Assistant backups.
- With **Database in memory** on, 3 GB of free memory while a scan runs (see below).

## Setup

1. Pick where the findings go, one or both:
   - **Teams:** create an incoming webhook for the channel.
   - **ntfy:** create a user with write access to the topics `alerts` and `reports` and a token
     for it (`ntfy access <user> alerts write-only`, the same for `reports`, then
     `ntfy token add <user>`). Known exploited findings go to `alerts` at priority 4, the digest
     to `reports` at priority 2 (silent on most phones). Other topic names: `NTFY_ALERTS=...` and
     `NTFY_REPORTS=...` in **Extra environment**.
2. Unless InfluxDB takes this over (step 4): on [healthchecks.io](https://healthchecks.io), create a check with a daily period and a grace
   time of a few hours. A scanner that has stopped looks exactly like a host with nothing to
   report; the check is what tells the two apart.
3. Set **Teams webhook URL**, **ntfy server URL** with **ntfy access token**, or both, and
   **healthchecks.io ping URL**. The add-on refuses to start without a channel and either the
   ping URL or InfluxDB (step 4), unless **Dry run** is on. A message counts as delivered once one channel took
   it; a channel that failed fails the healthchecks.io check rather than being retried, so the
   other channel never gets the same message twice.
4. Optionally, InfluxDB: create a database `trivy` with a short default retention policy for the
   findings and a long one named `y2` for the rest (other name: `INFLUX_RP_LONG=...` in **Extra
   environment**), and a user that may only write to it:
   ```
   CREATE DATABASE trivy WITH DURATION 90d NAME d90
   CREATE RETENTION POLICY y2 ON trivy DURATION 730d REPLICATION 1
   CREATE USER trivy_hassio WITH PASSWORD '...'
   GRANT WRITE ON trivy TO trivy_hassio
   ```
   Then set **InfluxDB URL**, **InfluxDB user** and **InfluxDB password**. With InfluxDB set and an
   alert on missing results, **healthchecks.io ping URL** may stay empty.
5. Start the add-on. The first scan runs at **Run at** (05:00 by default) and records a baseline.
   To run it right away, add `RUN_ON_START=1` to **Extra environment** for one start.

To try it without sending anything, turn on **Dry run** and add `RUN_ON_START=1`: the log then
shows the scan and the message it would have sent.

## Options

| Option | Required | Meaning |
|---|---|---|
| `teams_webhook_url` | one channel | Teams incoming webhook for findings and the digest. |
| `ntfy_url` | one channel | Root URL of an ntfy server, for example `https://ntfy.example.org`. Needs `ntfy_token`. |
| `ntfy_token` | with `ntfy_url` | ntfy access token (`tk_...`) of a user that may publish to `alerts` and `reports`. |
| `hc_ping_url` | this or InfluxDB | healthchecks.io ping URL, without `/start` or `/fail`. |
| `influx_url` | this or the ping URL | Root URL of an InfluxDB 1.x server, for example `http://influxdb.example.org:8086`. Needs user and password. |
| `influx_user` | with `influx_url` | An InfluxDB user with write access to the database `trivy`. |
| `influx_password` | with `influx_url` | That user's password. |
| `host_label` | yes | Name of this host in the messages (default `hassio`). |
| `run_at` | yes | Daily scan time, `HH:MM` in Home Assistant's time zone (default `05:00`). |
| `digest_day` | yes | Day of the weekly digest, 1 = Monday ... 7 = Sunday (default 1); 0 turns the digest off. |
| `extra_env` | no | `KEY=VALUE` settings passed to the scan script as they are, for example `STALE_DAYS=90` or `RUN_ON_START=1`. Settings the add-on sets itself are refused. This option is shown in clear text: never put a secret here. |
| `dry_run` | no | Log what would be sent instead of sending it, and ping nothing. |
| `db_in_memory` | no | Keep the vulnerability database in memory during a scan instead of on disk (default off). See below. |

## Database in memory

Trivy downloads its vulnerability database for every daily scan and unpacks it to about 2 GB. On an
SSD that is 2 GB written a day, nearly everything this add-on writes. With `db_in_memory` on, the
database goes to memory instead and is removed when the scan is done. The scan cache and temporary
image files stay on disk.

Leave it off on a host with little memory: it takes 3 GB of free memory while a scan runs, or one
and a half times the database's last size if that is more. The add-on checks before every scan. When
there is less, or the download to memory fails, that scan uses the disk as usual and the log says
so. Another limit in MB: `DB_MEMORY_MB=...` in **Extra environment**.

## Exceptions

Images you have decided to live with go in `exceptions.txt` in this add-on's folder of
`addon_configs` (reachable with the Samba or File editor add-on). They are still scanned, but
left out of the digest's overdue list (a known exploited finding is still sent), and the weekly
digest lists each one when its review date has passed:

```
# <image reference, shell glob>  <review date YYYY-MM-DD>  <reason>
ghcr.io/example/addon-*  2027-01-31  upstream fix pending, LAN only
```

The add-on creates the file, with this format in its header, on its first start.

## Log

The scan script logs each run, every new finding (`NEW`), every finding that disappeared
(`RESOLVED`, with the date it was first seen) and every known exploited finding it sent (`KEV`). The proxy logs every refused Docker call as a `403`
line, except one expected refusal per image per scan: Trivy first looks an image ID up as if it
were a Docker Hub name, and only uses the plain ID after that fails.
