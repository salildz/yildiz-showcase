<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo.png" alt="Yıldız" width="360">
  </picture>
</p>

<p align="center">
  <b>A self-healing cafeteria and turnstile system for a school.</b><br>
  Built so that lunch keeps flowing when the server, the network or a turnstile breaks.
</p>

<p align="center">
  <a href="#türkçe-özet">Türkçe özet</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/testing.md">Testing</a> ·
  <a href="docs/turnstile-card.md">Turnstile card</a> ·
  <a href="docs/decisions.md">Decisions</a>
</p>

---

> **About this repository.** This is a write-up of the project, not its source. The code lives in a private
> repository. Everything here (screenshots, numbers, design notes) comes from that code and its test runs. The people,
> payments and schools in the screenshots are generated demo data.

## Türkçe özet

Yıldız, bir okulun yemekhane turnike sistemini yenileyen bir proje: eski, kendi başına takılan ve elle toparlanan bir
sistemin yerine, mevcut kart okuyucularını değiştirmeden çalışan ve kendini toparlayan bir sistem. Okul tek bir Windows
PC'de PostgreSQL, bir API, bir cihaz gateway'i ve bir bekçi servisiyle çalışır; arayüz React. Asıl fikir şu: **kararı
turnike verir**. Her turnike kendi hafızasındaki listeye bakar; sunucu sadece o listeyi güncel tutar. Böylece sunucu,
ağ ya da veritabanı çökse de ödemesini yapmış öğrenci yemeğe girer. Sistem evde, gerçek cihaz olmadan, bozulabilen
sanal turnikelerle ve bir dönemi baştan sona oynatan senaryolarla geliştirildi. Bahar 2027'de tek turnikede pilot
planlanıyor. Bu repo projenin anlatımıdır; kaynak kod gizli bir repoda.

## The problem

A school runs its cafeteria on turnstiles with card readers. Families pay monthly; a student who has paid walks
through, one who hasn't is turned away, and the desk staff take payments, issue cards and print receipts all day.

The legacy system doing this ran on an unsupported Windows 7 machine with SQL Server 2014. It needed a nightly "send
permissions" job to keep the turnstiles up to date, and when something went wrong, someone had to notice and fix it
by hand.

Yıldız replaces it **without replacing the readers**, on a single Windows PC, with one operator at the desk. Parents
never use it.

## What "never gets stuck" means

No system never fails. Here it means three things:

1. **When a part breaks, lunch keeps flowing.**
2. **The system notices the problem and fixes it itself.**
3. **If it can't, it says exactly what is broken, right away.**

Everything below follows from those three sentences.

## Five design rules

| # | Rule | Why |
| --- | --- | --- |
| 1 | **The turnstile decides.** Each turnstile holds its own list of who may pass and until when, and decides on its own. | The server, network or database can be down and a paying student still gets lunch. |
| 2 | **No command queue, only a desired state.** The database holds what *should* be on each device. The gateway reads the device, computes the difference and writes only that. Every device operation is idempotent. | A lost command or a factory-reset device fixes itself on the next round. Nothing can get stuck in a queue, because the next job is always "write the latest state". |
| 3 | **Every device in its own process.** | A hung native SDK call can't be cancelled inside a thread. A supervisor kills that device's worker process and starts a new one; the other turnstiles never notice. |
| 4 | **The system watches itself.** Last seen, drift, log position and last error of every device are on the dashboard. | Problems are visible before anyone has to ask. |
| 5 | **Few parts.** PostgreSQL, an API, a gateway (and a small watchdog). No Redis, no message broker, no microservices. | Every extra part is one more thing that can get stuck. |

## Architecture

```mermaid
flowchart TB
    subgraph PC["One Windows PC"]
        direction TB
        Web["Web app / desktop app<br/>React 19"] -- HTTPS + SignalR --> API["Yildiz.Api<br/>ASP.NET Core · business rules"]
        API -- EF Core --> DB[("PostgreSQL 18<br/>desired state · payments · passes")]
        GW["Yildiz.Gateway<br/>supervisor"] -- "LISTEN/NOTIFY · tables" --> DB
        Sentinel["Yildiz.Sentinel<br/>watchdog"] -. "probes, restarts" .-> API
        Sentinel -. "heartbeat age" .-> GW
        Sentinel -. "service check" .-> DB
        GW --> W1["worker process · T1"]
        GW --> W2["worker process · T2"]
        GW --> W3["worker process · T3"]
    end
    W1 --> T1["Turnstile 1<br/>decides from its own list"]
    W2 --> T2["Turnstile 2"]
    W3 --> T3["Turnstile 3"]
```

- **The API and the gateway never call each other.** They talk only through PostgreSQL (tables plus `LISTEN/NOTIFY`), so
  either one can crash and the other keeps working.
- **The gateway knows no business rules.** It applies `access_grants`, the desired state the API computes, and pulls
  the turnstiles' logs back.
- **One driver interface, four implementations:** the vendor SDK bridge (P/Invoke), a simulator driver over HTTP, an
  in-memory fake for unit tests, and a driver for our own ESP32 turnstile card. Everything above the driver runs the
  same code at home and at school.

More in [docs/architecture.md](docs/architecture.md).

## Engineering highlights

- **Desired state with snapshot-safe change reads.** A trigger bumps a grant's version on every change, but a version
  becomes visible only at commit. So the gateway also records the oldest transaction still running when it reads
  (`pg_snapshot_xmin`), and its next read fetches again whatever later transactions touched. No change is missed, none
  is written twice.
- **Log epochs.** A turnstile that is factory-reset starts its log index again from zero. The gateway notices the index
  going backwards, opens a new epoch, raises an alert and runs a full reconcile. Passes are unique per
  `(device, epoch, index)`, inserted with `ON CONFLICT DO NOTHING`: every card read is recorded exactly once.
- **A healing ladder per device.** Reconnect three times → restart the worker process → (optionally) power-cycle the
  turnstile through a network relay → raise an alert. Every step is logged and shown on the device panel.
- **A watchdog for the services themselves.** Windows restarts a crashed service, but not one that runs and doesn't
  answer. `Yildiz.Sentinel` probes the API's health endpoint, the gateway's heartbeat and PostgreSQL every 15 seconds,
  restarts what stopped answering (with a grace period and an hourly budget), and serves its own status page on its own
  port, because when the API is down the app can't tell anyone anything.
- **A recovery screen instead of an error page.** When the browser loses the server, the screen stays where it was and
  an overlay says "the system is recovering". It polls until the server is back, then refreshes every query. After a
  minute it offers the watchdog's status and a restart button. Forms keep drafts, and payments carry a request id, so a
  retried payment is never recorded twice.
- **Backups that prove themselves.** Every backup is restored into a scratch database and compared table by table
  against counts taken from the dump's own snapshot. Copies go to a second disk and, encrypted (AES-256-GCM), to a cloud
  folder. Once a week a copy is restored and checked again. A clock guard stops old backups from being deleted when the
  server's clock jumps forward.
- **A ten-step term rollover wizard** that prepares everything first and changes the live term last, with undo for the
  preparation steps and a full, audited cancel afterwards (back to the backup taken right before the switch).
- **Migration with a shadow mode.** The legacy SQL Server database is read, never written, and imported in a single
  transaction with a reconciliation report. In shadow mode Yıldız runs beside the old system every school day and
  compares, person by person, who the old system let in with what Yıldız would have decided; every difference needs a
  known reason.
- **Our own turnstile card.** In case the vendor SDK never arrives, an ESP32 board that speaks the same protocol as the
  simulator, decides offline, keeps its log in flash that survives a power cut on any byte, and updates its firmware
  over the air with automatic rollback. See [docs/turnstile-card.md](docs/turnstile-card.md).

## Tested without the hardware

The vendor SDK hadn't arrived when development started, so about 90% of the system was built and tested against a
**simulator**: virtual turnstiles that keep their own lists, decide with the real rules, write logs with real event
codes, and break on demand (cable pulled, slow answers, hung calls, power cuts, factory resets, clock drift, full
memory).

On top of that:

- **Real-life scenarios** replay a whole school term on a virtual clock: term opening, September's payment wave, an
  ordinary month, snow days, bad days, term end. Desk work goes through the API like a real operator; checkpoints verify
  the system along the way. The same scenarios are the acceptance tests and the live demo.
- **Load tests** with five years of history: a full lunch rush, bulk jobs during lunch, a turnstile that was offline all
  day. Then a stress run at three times the school's size with ten years of history.
- **Contract tests** run the same suite against every driver, so the simulator can't drift from the real device.

| Lunch rush, school size, 5 years of history | Result |
| --- | --- |
| Card reads in 10 minutes, 3 turnstiles | 1,694, each recorded exactly once |
| Card read → live screen, p95 | 2.9 s (logs are pulled every 3 s) |
| Payment at the desk → turnstile | 0.1 s |
| Desk screens, p95 | 0.2 s |
| Offline turnstile's backlog after reconnect (stress) | 9,720 reads in 38 s, none lost |

More in [docs/testing.md](docs/testing.md).

## Screenshots

The "school in use" demo: a generated school that has been running the system since August 2025, opened on a Monday
in February 2027 at 11:30, just before lunch.

The interface is in Turkish, the language of the people using it.

| | |
| --- | --- |
| ![Home](images/home.png) **Home.** Today's meals, takings and refusals, the alerts (here: the watchdog restarted the gateway overnight) and the devices at a glance. | ![Live](images/live.png) **Live screen.** Every card read as it happens, with the reason for a refusal. T3 serves only the high school, so a primary-school card is unknown there. |
| ![Devices](images/devices.png) **Device panel.** T2's cable was pulled in the simulator: "no connection", the last error, an open alert. The others carry on. | ![Person](images/person.png) **A student's page.** Why the turnstile refuses right now, the unpaid months, the card, the family with a sibling discount. |
| ![Monthly report](images/monthly.png) **Monthly report.** Charges, collected, snow-day credits and what is left, month by month; Excel and PDF from the same document. | ![Term rollover](images/rollover.png) **Term rollover.** Ten steps: prepare everything while the school keeps running, switch the term last. |

![Simulator](images/simulator.png)
**Simulator.** Virtual turnstiles with their own lists and logs, a card wallet, the real-life scenarios and a virtual
clock that can stop, run at 3600× or jump a day.

## Stack

| Layer | Choice |
| --- | --- |
| Backend | .NET 10 (LTS), ASP.NET Core, EF Core, SignalR, ASP.NET Identity |
| Database | PostgreSQL 18 (outbox with `SKIP LOCKED`, `LISTEN/NOTIFY`, audit triggers, ICU collation for Turkish names) |
| Frontend | React 19, TypeScript, Vite, TanStack Router / Query / Table, shadcn/ui, Tailwind v4 |
| Desktop | Electron shell with its own recovery page and desktop alerts |
| Reports | ClosedXML (Excel), QuestPDF (PDF) |
| Firmware | ESP-IDF 5.4, C++ (ESP32) |
| Tests | xUnit + Testcontainers, Playwright, Pester, host-side firmware tests, simulator chaos scenarios |
| Deployment | Self-contained Windows services, Inno Setup installer and updater with automatic rollback, tried end to end in Windows Sandbox |

## By the numbers

As of November 2026:

- ~42,000 lines of C# in the application and ~29,000 in tests
- ~29,000 lines of TypeScript/React and ~11,000 lines of firmware C++
- ~880 .NET test methods, ~190 web and end-to-end tests, ~190 firmware host tests
- 27 decision records, 10 phases, 1 developer

## How it was built

The project followed a written roadmap in phases (preparation, device proof of concept, core, simulator, gateway,
interface, term operations, reports, resilience, migration and shadow mode, pilot), each with its own step plan and a
"done when" checklist. Every larger decision got a short decision record. Every business rule has a test, and a phase
is not done while a test is red.

Development was done with [Claude Code](https://claude.com/claude-code) as a pair programmer, working from that roadmap
and a project rule file: small steps, each one building, passing its tests and becoming a commit of its own.

## Status

- **Done:** core, simulator, gateway, interface, term operations, reports, resilience (except the on-site acceptance
  test), migration tooling and shadow mode.
- **Waiting:** the vendor SDK for the existing readers, and with it the real-device driver.
- **Next:** a pilot on one turnstile in spring 2027, the full switch in summer 2027.

---

© 2026 Salih Yıldız. All rights reserved. This repository contains documentation and screenshots only.
