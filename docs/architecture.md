# Architecture

[← Back to the overview](../README.md)

Yıldız runs on one Windows PC at the school as four Windows services: PostgreSQL, the API, the device gateway and a
small watchdog. The web app is served by the API; a thin desktop app wraps it on the desk PCs.

## The parts

| Part | Job | Knows business rules? |
| --- | --- | --- |
| `Yildiz.Domain` | Charges, payment allocation, who may pass until when. Pure C#, no database; tested without one. | Yes, all of them |
| `Yildiz.Data` | EF Core mappings and migrations, audit triggers, the reads the gateway uses. | No |
| `Yildiz.Api` | ASP.NET Core: endpoints, SignalR hubs, sign-in, reports, backups, maintenance wizards, nightly jobs. Serves the React app. | Uses the domain |
| `Yildiz.Gateway` | A supervisor process plus one worker process per device. Applies the desired state, pulls logs, heals devices. | **No** |
| `Yildiz.Sentinel` | Watchdog: probes the other services, restarts what stopped answering, serves its own status page. | No |
| `Yildiz.Devices.*` | The driver interface and its implementations (our ESP32 turnstile card, simulator, in-memory fake). | No |
| `Yildiz.Simulator` | Virtual turnstiles, card wallet, fault injection, virtual clock, scenario player. A separate app. | Device rules only |

The API and the gateway never call each other. Each writes and reads PostgreSQL; `LISTEN/NOTIFY` wakes the other side
up. If the API is down, the gateway keeps the turnstiles in sync and keeps pulling passes. If the gateway is down, the
desk keeps taking payments and the turnstiles keep deciding from their lists; the gateway catches up when it is back.

## Desired state, not commands

The table `access_grants` holds, for every person, what every turnstile *should* know: the card, the school, and the
date range the person may pass. The API recomputes a person's grant in the same transaction as anything that touches it
(a payment, a cancelled payment, a new card, a closed meal day, a tariff change), with the person's grant row locked
first so two desks, or a desk and the nightly recompute, never overwrite each other.

The turnstile receives a **validity end date**, not a yes/no. When the paid month ends, the device refuses on its own;
there is no nightly "send permissions" job to forget.

```mermaid
sequenceDiagram
    participant Desk as Desk (web)
    participant API
    participant DB as PostgreSQL
    participant GW as Gateway
    participant T as Turnstile
    Desk->>API: record payment
    API->>DB: payment + recompute grant (one transaction)
    DB-->>DB: trigger bumps version, NOTIFY access_grants_changed
    DB-->>GW: notification (just a wake-up)
    GW->>DB: read changed grants since last read
    GW->>T: upsert user (card, valid until)
    T-->>T: next card read decides from its own list
```

The notification is only a wake-up. If it is lost, the full reconcile (every 15 minutes, and whenever the device's user
count looks wrong) reads the whole list from the device, compares it with `access_grants` and fixes missing, extra and
different entries. Writing the same user twice is harmless, so a retry can never make things worse.

**Reading changes safely.** A version number taken from a sequence becomes visible only when its transaction commits,
so "give me everything above version N" can skip a row that a slower transaction commits later. The gateway's read
also takes the oldest transaction still in flight (`pg_snapshot_xmin`); a trigger stores the writing transaction's id
on each row, and the next read fetches again every row changed by a transaction from that point on. A per-device
memory of what was written keeps the same version from being written twice.

The `outbox` table still exists, but only for one-off jobs that are not state: "reconcile this device now", "set the
clocks and settings". It is consumed with `FOR UPDATE SKIP LOCKED`.

## One process per device

A device call that hangs (a half-open connection, a card that stops answering mid-request) cannot be reliably
cancelled from inside a thread. So the gateway is a **supervisor** that runs
the sync logic (reconcile, log pulling, health) as one task per device, and sends every device call to that device's
**worker process**: the same executable started with `--worker`, speaking JSON lines over stdin/stdout. The supervisor
gives every call a deadline (10 s; 60 s for full list and log reads). When it passes, the worker is killed and the
next call starts a fresh one. The other turnstiles never notice.

## Passes: exactly once

Every 3 seconds the gateway reads the device's log after the last index it stored and inserts the new entries into
`passes` with `ON CONFLICT DO NOTHING`, then moves the cursor. The cursor is read from the database on every pull, so a
restored backup rewinds it too and the gap is pulled again.

A factory-reset turnstile starts counting from zero. The gateway remembers a fingerprint of the entry under its cursor
(event, card, device time); when the index goes backwards or the fingerprint no longer matches, it opens a new **log
epoch**, raises an alert and reconciles fully. Passes are unique on `(device, epoch, index)`. Logs that were overwritten
before they could be pulled are reported as lost, not silently skipped.

A database trigger sends `NOTIFY passes_inserted` with the new ids; the API forwards them over SignalR to the live
screen and the home page.

## Device health and self-healing

Every device is in one of five states, computed in the domain layer: **in sync**, **syncing**, **drift**, **no
connection**, **disabled**. When a device stops answering, the gateway climbs a ladder:

1. Reconnect, three times.
2. Restart the device's worker process.
3. If enabled, cut and restore the turnstile's power through a network relay (Shelly).
4. Raise an alert, with a sound, on the dashboard and the desktop app.

The step is chosen from what has already been tried, not from a counter, and every step is recorded in `device_events`;
the device panel shows the last 24 hours. A device that answers but keeps refusing writes raises a drift alert after
five minutes. Each night the gateway sets every device's clock, and checks its settings against the desired settings.

**A suspicious server clock.** If a device's clock differs from the server by more than an hour and no other device has
agreed with the server in the last half hour, the gateway assumes the *server* may be wrong. It does not write the
clock, raises an alert, and waits until an administrator confirms the time.

## The watchdog

Windows restarts a service that crashes, but not one that keeps running and stops answering: an API that is stuck, a
gateway that lost its database. And when the API is down, the web app has nobody to ask.

`Yildiz.Sentinel` is a small fourth service:

- Every 15 seconds it checks PostgreSQL, the API's `/health`, the gateway's heartbeat age and the disks.
- A service that fails three rounds in a row is stopped and started again; if it does not stop, its process is killed
  (never PostgreSQL's). A grace period follows every start, and at most three restarts per hour are attempted before it
  only warns.
- It serves its own status page on its own port, with restart, stop and start buttons. A service stopped by hand stays
  stopped until someone starts it.
- While the database is down, its own events wait in memory.

## The web app when the server is gone

The web client watches every response. When the server becomes unreachable, a full-screen overlay ("the system is
recovering") covers the screen without unmounting it, polls `/health` every 5 seconds, and when the server answers,
invalidates every query and continues. After a minute it shows the watchdog's status and a restart button. A service
worker keeps the app shell, so a reload during an outage still shows the recovery screen instead of the browser's error
page.

Payments carry a client-generated request id that is unique in the database: a payment retried after a lost response
returns the one already recorded. New-person and payment forms keep a draft in the browser for a day.

## Data and audit

- Every write lands in an audit log through a PostgreSQL trigger in the same transaction, with the signed-in user.
  A new table either gets the trigger or is listed, with a reason, among the unaudited ones; a test enforces it.
- Nothing financial is deleted: payments and cards are cancelled with a reason.
- Money is `decimal` / `numeric(12,2)`. Time comes from `TimeProvider` everywhere, so the whole system can run on a
  virtual clock; `DateTime.Now` is a build error.
- Every user-facing text, in the web app and in server-made receipts and reports, comes from shared locale files.
  API errors return codes, not text.
- Turkish-safe strings: culture-sensitive string APIs break the build; names use an ICU collation; search finds
  "Işık" when you type "isik".
- Personal data has a retention policy: people who left are anonymised after a configurable number of years, including
  their rows in the audit log.

## Backups

- A nightly backup with `pg_dump`, restored into a scratch database and compared table by table against row counts
  taken from the dump's own snapshot.
- Each good backup is copied to a second disk and, encrypted with AES-256-GCM, to a cloud-synced folder.
- A weekly restore test opens a copy (second disk, then cloud, then local) and checks it again.
- Old backups are pruned only while the clock is trustworthy and never more than half a folder at once.
- A rehearsal mode opens the latest backup as a separate database and runs the app on another port with a banner, so
  the staff can try something risky on yesterday's data.

## Term rollover

Closing a school year is a ten-step wizard: backup, new term draft, students, staff, September opening, cards,
**switch term**, archive, device report, device upkeep. The order is "prepare everything, change the live system last".
Until the switch, the school keeps working on the old term and each preparation step can be undone. After the switch,
the whole rollover can still be cancelled: the system shows what would be lost (payments, meal tickets, and every
other table people wrote to since), asks for a reason, and goes back to the backup taken right before the switch with a
database rename, keeping the cancelled database for 30 days.

## Installation and updates

- One installer sets up PostgreSQL, the database, the four services with recovery settings, a local root certificate
  and server certificate for HTTPS on the school network, firewall rules and power settings. Every step is idempotent
  and has a dry run.
- Generated passwords are never shown; they are stored with DPAPI, readable by administrators only.
- An update stops the services, takes a verified backup with the installed version, swaps the folders, migrates the
  schema, starts and checks health. If anything fails, it rolls back the folders and, if the schema already moved, the
  database.
- The whole flow (install, uninstall keeping data, reinstall, uninstall removing data, second PC, update, broken
  update, rollback) runs unattended in a clean Windows Sandbox.
