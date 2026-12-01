<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo.png" alt="Yıldız" width="380">
  </picture>
</p>

<h3 align="center">A self-healing cafeteria turnstile and payment system for a school</h3>

<p align="center">
  The server can crash, the network can drop, a turnstile can hang. Lunch keeps flowing.
</p>

<p align="center">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white">
  <img alt="PostgreSQL 18" src="https://img.shields.io/badge/PostgreSQL-18-4169E1?logo=postgresql&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-ESP--IDF%205.4-E7352C?logo=espressif&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/status-pilot%20spring%202027-F59E0B">
</p>

<p align="center">
  <a href="https://yildizpass.com"><b>Product site: yildizpass.com</b></a>
</p>

<p align="center">
  <a href="#the-problem">Problem</a> ·
  <a href="#five-design-rules">Design rules</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#what-happens-when">Failure modes</a> ·
  <a href="#tested-without-the-hardware">Testing</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="docs/">Deep dives</a>
</p>

<p align="center">
  <img src="images/home.png" alt="The home screen during lunch" width="900">
</p>

> [!NOTE]
> This repository is a **case study**, not the source. The code lives in a private repository; everything here
> (design, numbers, screenshots) comes from that code and its test runs. All people, payments and schools in the
> screenshots are generated demo data.

## At a glance

- **What:** replaces a school's legacy cafeteria system (Windows 7, SQL Server 2014) end to end, down to the
  electronics: each of the three turnstiles gets [our own ESP32 turnstile card](docs/turnstile-card.md), and students
  keep their existing 125 kHz cards. Families pay monthly; paid students walk in, the rest are turned away; the desk takes
  payments, issues cards and prints receipts all day.
- **Where:** one Windows PC on the school network. Four services: PostgreSQL, an API, a device gateway and a watchdog.
  One operator at the desk. Parents never log in.
- **The core idea:** *the turnstile decides.* Each turnstile keeps its own list of who may pass until when. The server
  only keeps that list right, so a paying student gets lunch even with the whole server down.
- **How it was proven:** a simulator of misbehaving turnstiles, whole school terms replayed on a virtual clock, and load
  tests with ten years of data, all before the real devices were available.

| ~71k | ~880 | 27 | 1,694 | 0 |
| :---: | :---: | :---: | :---: | :---: |
| lines of C#, 40% of it tests | .NET tests, plus ~380 web, e2e and firmware tests | decision records | card reads in a 10-minute lunch rush | lost or doubled passes |

## The problem

The legacy system ran on an unsupported OS and depended on a daily job to push permissions to the turnstiles. The job
didn't always run, the devices quietly drifted away from the truth, and nothing in the system noticed. Fixing it meant
someone finding the problem and repairing it by hand.

No system never fails, so the goal was defined precisely. **"Never gets stuck"** means:

1. **When a part breaks, lunch keeps flowing.**
2. **The system notices the problem and fixes it itself.**
3. **If it can't, it says exactly what is broken, right away.**

Every design decision below traces back to one of those three sentences.

## Five design rules

| | Rule | What it buys |
| :---: | --- | --- |
| **1** | **The turnstile decides.** It holds the list and a validity end date for each person, and decides on its own. | Server, network or database down: paying students still pass. No nightly "send permissions" job to forget. |
| **2** | **No command queue, only desired state.** The database says what each device *should* hold; the gateway reads the device, diffs, and writes only the difference. Every device call is idempotent. | A lost message or a factory-reset device fixes itself on the next round. There is no queue to clog, because the next job is always "write the latest state". |
| **3** | **Every device in its own process.** | A device call that hangs can't be reliably cancelled inside a thread. The supervisor kills that device's worker and starts a fresh one; the other turnstiles never notice. |
| **4** | **The system watches itself.** Last seen, drift, log position and last error of every device are on the dashboard. | Problems are visible before anyone has to ask. |
| **5** | **Few parts.** PostgreSQL, an API, a gateway, and a deliberately small watchdog. No Redis, no broker, no microservices. | Every extra part is one more thing that can get stuck. |

## Architecture

```mermaid
flowchart TB
    subgraph PC["One Windows PC"]
        direction TB
        Web["Web app / desktop app<br/>React 19"] -- "HTTPS + SignalR" --> API["Yildiz.Api<br/>business rules"]
        API -- "EF Core" --> DB[("PostgreSQL 18<br/>desired state · payments · passes")]
        GW["Yildiz.Gateway<br/>supervisor, no business rules"] -- "tables + LISTEN/NOTIFY" --> DB
        Sentinel["Yildiz.Sentinel<br/>watchdog"] -. "probe / restart" .-> API
        Sentinel -. "heartbeat" .-> GW
        Sentinel -. "service check" .-> DB
        GW --> W1["worker · T1"]
        GW --> W2["worker · T2"]
        GW --> W3["worker · T3"]
    end
    W1 --> T1["Turnstile 1<br/>decides from its own list"]
    W2 --> T2["Turnstile 2"]
    W3 --> T3["Turnstile 3"]
```

- **The API and the gateway never call each other.** They meet only in PostgreSQL, so either can crash while the other
  keeps working.
- **The API computes, the gateway applies.** Every payment, card change or calendar change recomputes the person's
  access grant in the same transaction. The gateway knows nothing about money or months; it just makes the devices match.
- **One driver interface, three implementations:** [our own ESP32 turnstile card](docs/turnstile-card.md), a simulator
  driver, and an in-memory fake for unit tests. The card and the simulator speak the same HTTP/JSON protocol, so
  everything above the driver is the same code at home, on the bench and at school.

### A payment, end to end

```mermaid
sequenceDiagram
    autonumber
    participant Desk as Desk
    participant API
    participant DB as PostgreSQL
    participant GW as Gateway
    participant T as Turnstile
    Desk->>API: record payment (with a request id)
    API->>DB: payment + recompute grant, one transaction
    DB-->>GW: trigger bumps version, NOTIFY (just a wake-up)
    GW->>DB: read grants changed since last read
    GW->>T: upsert user: card, valid until month end
    Note over T: next card read decides locally,<br/>server or no server
```

Measured: **0.1 s** from the desk to the turnstile. If the notification is lost, a full reconcile closes the gap anyway.

More in [docs/architecture.md](docs/architecture.md).

## What happens when…

These are the acceptance criteria, each one covered by an automated scenario.

| Failure | What the system does |
| --- | --- |
| **The server is completely off** | Turnstiles keep deciding from their lists. When it comes back, every read from the gap is pulled, none lost. |
| **A turnstile hangs mid-call** | Its worker process is killed and replaced within 30 s. The other turnstiles are unaffected. |
| **A turnstile's cable is pulled** | The panel shows "no connection", the healing ladder runs (reconnect, new worker, optional power cycle through a relay), then an alert. Its reads arrive when it is back. |
| **Someone factory-resets a turnstile** | The log index going backwards opens a new log epoch; a full reconcile rewrites the list. |
| **The gateway process is killed** | Windows and the watchdog bring it back within 30 s; it resumes where it left off, no doubled passes. |
| **The API is up but stops answering** | The watchdog notices within three rounds and restarts it. Browsers show "recovering" instead of an error and carry on where they were when it's back. |
| **The power goes out** | The PC boots, the services start in order, the database recovers. Turnstiles kept their lists and logs. |
| **The server's clock jumps** | Turnstile clocks are not overwritten while no device agrees with the server; old backups are not pruned. An admin confirms the time. |
| **A payment request is retried after a timeout** | The request id is unique in the database: the first payment is returned, never a second one. |

## Engineering highlights

<details open>
<summary><b>Snapshot-safe change reads</b></summary>

A grant's version comes from a sequence, but becomes visible only at commit, so "everything above version N" can skip a
row that a slower transaction commits later. The gateway also records the oldest transaction still in flight
(`pg_snapshot_xmin`), and its next read fetches again whatever those transactions touched. No change is missed, none
is written twice.
</details>

<details>
<summary><b>Exactly-once passes, even across factory resets</b></summary>

Logs are pulled every 3 seconds after a stored cursor and inserted with `ON CONFLICT DO NOTHING` on
`(device, epoch, index)`. A fingerprint of the entry under the cursor detects a device that started counting from zero;
the gateway opens a new epoch and reconciles. Logs overwritten before they could be pulled are reported, not hidden.
</details>

<details>
<summary><b>A watchdog for the services themselves</b></summary>

Windows restarts a crashed service but not one that runs and doesn't answer. `Yildiz.Sentinel` probes the API, the
gateway's heartbeat and PostgreSQL every 15 seconds, restarts what stopped answering with a grace period and an hourly
budget, and serves its own status page with restart buttons, because a dead API can't warn anyone.
</details>

<details>
<summary><b>Backups that prove themselves</b></summary>

Every backup is restored into a scratch database and compared table by table with counts from the dump's own snapshot.
Copies go to a second disk and, AES-256-GCM encrypted, to a cloud folder; a weekly restore test opens a copy and checks
it again. A rehearsal mode runs the app on yesterday's backup on another port, so risky work can be tried first.
</details>

<details>
<summary><b>A term rollover you can cancel</b></summary>

Closing a school year is a ten-step wizard: prepare everything on a draft term while the school keeps running, switch
the term last in one transaction right after a verified backup. Preparation steps can be undone; after the switch, the
whole rollover can still be cancelled back to that backup, with an audited reason and a list of what would be lost.
</details>

<details>
<summary><b>Migration with a shadow mode</b></summary>

The legacy SQL Server database is only ever read. The import runs in one transaction and ends with a reconciliation
report. Then Yıldız runs beside the old system: every school day it compares, person by person, who the old system let
in with what Yıldız would have decided. The switch waits for ten school days in a row without an unexplained difference.
</details>

<details>
<summary><b>Our own turnstile card</b></summary>

Nothing of the legacy hardware stays in the loop. One ESP32 board per turnstile reads the students' existing cards,
speaks the simulator's protocol, decides offline, counts a pass
only when the arm actually turns, enforces once-a-day across turnstiles over signed UDP, keeps its log in flash that
survives a power cut at any byte (~30,000 tested cut points), and updates over the air with automatic rollback.
[More →](docs/turnstile-card.md)
</details>

## Tested without the hardware

The turnstile cards were still being designed when development started, so the system was built against a
**simulator**:
virtual turnstiles that keep their own lists, decide with the real rules, log real event codes, and break on demand
(cable pulled, slow answers, hung calls, power cuts, factory resets, clock drift, full memory).

- **Real-life scenarios** replay a whole term of a 1,500-student school on a virtual clock: term opening, September's
  payment wave, an ordinary month, bad days, term end. Desk work goes through the real API as a signed-in operator;
  checkpoints compare every turnstile's list with every person's page. The same timelines are the acceptance tests *and*
  the live demo for the school staff, so what they see is what was tested.
- **Load tests** at school size with five years of history, and a stress run at three times the size with ten years
  (11.8 million rows).
- **Contract tests** run one suite against the simulator and the turnstile card (and its PC emulator), so the two can't
  drift apart. The same real-life scenarios also run on three card emulators in Docker.
- **Resilience e2e tests** stop the API, the database, the gateway or everything, and check the app recovers on its own.

| Lunch rush at school size, 5 years of history | Result |
| --- | --- |
| Card reads in 10 minutes across 3 turnstiles | **1,694**, each recorded exactly once |
| Card read → live screen, p95 | **2.9 s** (logs are pulled every 3 s) |
| Payment at the desk → turnstile | **0.1 s** |
| Desk screens, p95 | **0.2 s** |
| Offline turnstile's backlog after reconnect (stress) | **9,720** reads in 38 s, none lost |

More in [docs/testing.md](docs/testing.md).

## Screenshots

The "school in use" demo: a generated school that has run on Yıldız since August 2025, opened on a Monday in February
2027, just after lunch began. The interface is in Turkish, the language of the people using it.

| | |
| --- | --- |
| ![Live](images/live.png) **Live screen.** Every card read as it happens, with the reason for each refusal. T3 serves only the high school, so a primary-school card is unknown there. | ![Devices](images/devices.png) **Device panel.** T2's cable was pulled in the simulator: "no connection", the last error, an open alert. The others carry on. |
| ![Person](images/person.png) **A student's page.** Why the turnstile refuses right now, the unpaid months, the card, and the family with its sibling discount. | ![Monthly report](images/monthly.png) **Monthly report.** Charged, collected, snow-day credits and what's left, month by month. Excel and PDF come from the same document. |
| ![Term rollover](images/rollover.png) **Term rollover.** Ten steps: prepare while the school keeps running, switch the term last. | ![Simulator](images/simulator.png) **Simulator.** Virtual turnstiles with their own lists and logs, a card wallet, real-life scenarios and a virtual clock. |

## Stack

| Layer | Choice |
| --- | --- |
| Backend | .NET 10 (LTS), ASP.NET Core, EF Core, SignalR, ASP.NET Identity, Serilog |
| Database | PostgreSQL 18: `LISTEN/NOTIFY`, an outbox with `SKIP LOCKED`, audit triggers, ICU collation for Turkish names |
| Frontend | React 19, TypeScript, Vite, TanStack Router / Query / Table, shadcn/ui, Tailwind v4, types generated from OpenAPI |
| Desktop | Electron shell with its own recovery page and desktop alerts |
| Reports | ClosedXML (Excel), QuestPDF (PDF), from one report model |
| Firmware | ESP-IDF 5.4, C++, FreeRTOS on ESP32 |
| Tests | xUnit + Testcontainers, Playwright, Pester, host-side firmware tests, simulator chaos scenarios |
| Delivery | Self-contained Windows services, Inno Setup installer, updater with automatic rollback, all tried unattended in Windows Sandbox |

## Built to last at a school

Small things that matter when the system will run for years with nobody technical nearby:

- **Turkish-safe by construction.** Culture-sensitive string APIs break the build; names sort with ICU; searching
  "isik" finds "Işık".
- **Virtual time everywhere.** `DateTime.Now` is a build error; everything uses `TimeProvider`, so a month-end or a whole
  term can be tested in minutes.
- **Nothing financial is deleted.** Payments and cards are cancelled with a reason. Every write lands in an audit log
  through a database trigger, in the same transaction, with the user who made it.
- **Errors are codes, texts are files.** The API returns error codes; every user-facing string, including receipts and
  reports, comes from shared locale files.
- **Privacy by policy.** Logs name people by id only. People who left are anonymised after a configurable number of
  years, including in the audit log.
- **Installs and updates itself safely.** Generated passwords are never shown and are stored with DPAPI. An update that
  fails its health check rolls itself back, schema included.

## Known limits

From the stress run at three times the school's size, written down rather than hidden:

- The debtors list grows linearly with the school: 0.6 s today, 2.4 s at triple size. The fix is known: sum eaten days
  per person-month in SQL instead of in .NET.
- A payment taken during a bulk write to 4,500 people reaches the turnstile in 15.7 s at p95 instead of 10. The fix:
  let the gateway pick up fresh grants between batches.

## How it was built

A written roadmap in ten phases (preparation, device proof of concept, core, simulator, gateway, interface, term
operations, reports, resilience, migration and shadow mode, pilot), each with a step plan and a "done when" checklist.
Every larger decision got a short [decision record](docs/decisions.md). Every business rule has a test, and a phase
isn't done while a test is red. Development was done with [Claude Code](https://claude.com/claude-code) as a pair
programmer: small steps, each one building, passing its tests and becoming its own commit.

## Status

| Phase | |
| --- | --- |
| Core, simulator, gateway, interface, term operations, reports | ✅ Done |
| Resilience | ✅ Done, on-site acceptance test pending |
| Migration tooling and shadow mode | 🔄 In progress |
| Turnstile card (YTK) | 🔄 Firmware done and tested on PC and bench, gateway driver done; school board next |
| Pilot on one turnstile | 📅 Spring 2027, full switch in summer 2027 |

## Deep dives

- [Architecture](docs/architecture.md): desired state, worker processes, exactly-once passes, healing, the watchdog,
  backups, term rollover, installation.
- [Testing](docs/testing.md): the simulator, real-life scenarios, load and stress results, contract tests.
- [Turnstile card](docs/turnstile-card.md): the ESP32 board in every turnstile, from task layout to power-cut-proof storage.
- [Decisions](docs/decisions.md): the records that shaped the system.

---

<sub>© 2026 Salih Yıldız. All rights reserved. This repository contains documentation and screenshots only.</sub>
