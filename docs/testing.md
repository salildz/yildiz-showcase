# Testing without the hardware

[← Back to the overview](../README.md)

The turnstile cards were still on the drawing board when development began, so the system was built against a
simulator that plugs in behind the driver interface. The simulator came first and defined the device protocol; the
[turnstile card](turnstile-card.md) was then built to speak exactly that protocol. Everything above the driver
(gateway, API, web app, reports) runs the same code against the simulator, the card's PC emulator and the real card,
and a contract test suite pins down what every device must do.

## The simulator

A separate application with its own web page. Each virtual turnstile is a card on the screen: arm, light, last ten
events, list size, connection state and fault buttons.

| Part | Behaviour |
| --- | --- |
| Virtual turnstile | Its own persistent user list and log, capacity and clock. Decides like the real device: is the card known, is today within its validity, has it passed today already. Logs with the real event codes. |
| Desk card reader | A card read at the desk goes straight to the open screen in the app. |
| Card wallet | Every card in the database, plus unknown ones; one click reads a card at any turnstile. |
| Virtual clock | Shared by the simulator, the API and the gateway (`TimeProvider`). Can be stopped, sped up or jumped, so the end of a month or a term is a few minutes away. |
| Relay | An imitation network relay, so the gateway's power-cycle step can be tested. |

**Fault injection**, per turnstile: offline, slow answers (0–30 s), calls that never return, random errors, power cut
(list and log survive), factory reset (list gone), full memory, clock drift, settings changed by hand, a long offline
period with logs piling up. Device quirks like a clock without a battery or a device that refuses duplicate cards can be
switched on and survive a power cut.

## Scenario tests

Seven scenarios run the simulator, the gateway and the API together on one virtual clock against a seeded school of 300
students. A template database is seeded once; every scenario runs in its own copy. Among them:

| Scenario | Expected |
| --- | --- |
| Lunch rush with unpaid, duplicate and unknown cards | The right people pass; every read recorded exactly once; the live screen keeps up |
| A turnstile's cable pulled during lunch | The others are unaffected; its reads arrive in full when it is back |
| Lunch without a server | Turnstiles keep deciding; all logs arrive when services return |
| Month rollover | Those who haven't paid the new month are refused the next day |
| A hung device | Its worker is replaced within 30 s; the others keep going |
| Term rollover rehearsal | Every device reaches the new state; progress is visible |

## Real-life scenarios

The scenario tests check one event at a time. The real-life scenarios replay a **whole term** of a realistic school:

| Scenario | What happens |
| --- | --- |
| Term opening | The rollover wizard end to end: backup, new calendar and tariffs, students renewed, cards, devices written |
| September | Free first days, a payment wave after payday, enrolments, sibling and prepayment discounts, paper meal tickets entered later |
| An ordinary month | Month opening, mid-month enrolment and leaving, partial payments, cancelled payments, lost cards, timed passes, teachers and guests |
| Bad days | During lunch: a turnstile offline, the server down, a hung device, clock drift, a power cut through the relay, full memory |
| Term end | The last month, debtors, archive, closing the term, nightly backup and restore test |

A scenario is a timeline of three kinds of steps:

- **Device steps** (card reads, faults, clock jumps) go to the simulator.
- **Desk steps** are what an operator would do at the desk. A client signs in to the API and calls its real endpoints
  over HTTP; the scenario holds no business rules, the API computes amounts and grants.
- **Checkpoints** stop the clock and verify the system: every turnstile's list against every person's page, every
  decision against the rules, debts against the cash register.

The same timelines run in two places: as **acceptance tests** (the clock jumps from step to step, fast or at full
school scale with 1,500 students), and in the **simulator's screen** as a live demonstration for the staff who use the
old system, who can pause the clock anywhere, open any screen, do their own work and continue. What is demonstrated is
exactly what is tested.

The same scenarios also run against three emulators of our own [turnstile card](turnstile-card.md) in Docker, running
the card's real firmware core on a PC.

## Load and stress tests

Measured on 10 November 2026, with the production gateway settings. The school-size seed has 1,500 students and five
years of history.

**At school size:**

| Test | Result |
| --- | --- |
| Lunch rush: 10 minutes, 3 turnstiles | 1,694 reads, 1,694 passes, none lost or doubled; each of five open screens got every pass once |
| Card read → live screen | p50 1.3 s, p95 2.9 s (logs are pulled every 3 s) |
| Payment → turnstile | 0.1 s |
| Desk screens (person page, payment) | p95 0.2 s |
| Reports and Excel | all well under 10 s; the longest 1.4 s |
| Nightly recompute (everyone) | 0.1 s |
| Verified backup | 11 s |

**At three times the size** (4,500 students, 360 staff, ten years of history, 11.8 million rows, lunch at seven times
the real rate, 21 reads per second):

| Test | Result |
| --- | --- |
| Lunch rush | 5,079 reads, each recorded once; card → screen p95 2.8 s |
| A turnstile offline all lunch | 9,720 reads arrived in 38 s after reconnecting, none lost, others unaffected |
| Screens, five users at once | p95 under 0.7 s |
| Term rollover | backup 75 s (222 MB), close and freeze 13.7 s, new term on the turnstiles in 21 s |

The stress run also showed where a growing school would hurt first, written down rather than hidden: the debtors list
grows linearly with the school (2.4 s at three times the size), and a payment taken during a bulk write of 4,500 people
reaches the turnstile in 15.7 s at p95 instead of 10. Two problems found at school size were fixed: the debtors list
slowing down over the years (closed terms are now frozen), and passes delayed during bulk writes (logs are now pulled
between batches).

Load tests can be run while being watched: the test opens the app in a browser on a test database, so you can see the
lunch rush land on the live screen.

## Contract tests

One suite runs against the simulator and the turnstile card (through its PC emulator, or a real card on the network):
write, read and delete users; validity dates; log index behaviour; capacity; error codes; a master card that always
passes; a user allowed several passes a day. If the card and the simulator ever disagree, the suite says so.

## The rest

- **Domain tests** without a database, for every business rule: charges, payment allocation, sibling discounts, snow
  day credits, grace days, who may pass.
- **API tests** against a real PostgreSQL 18 in a container (Testcontainers), applying every migration first. A test
  fails if the model changed without a migration, if an endpoint has no explicit authorisation policy, or if an error
  code has no text.
- **End-to-end tests** with Playwright start the simulator, API, gateway and watchdog, and include resilience tests that
  stop the API, the database, the gateway, or everything, and check that the app recovers on its own.
- **Firmware host tests** run the turnstile card's core on a PC, including storage tests that cut the power at every
  byte of a write.
- **Deployment scripts** are tested with Pester, and the installer runs unattended in a clean Windows Sandbox.
