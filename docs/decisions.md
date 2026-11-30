# Selected decisions

[← Back to the overview](../README.md)

Every larger decision in the project gets a short decision record: context, decision, consequences. There are 27 so
far. These are the ones that shaped the system most, summarised in English.

## Architecture

**Grant changes rely on a version and NOTIFY, not on an outbox.** Writing an outbox row for every change in who may pass
would be exactly the command queue that design rule 2 rejects: it can clog, reorder, or lose a message and leave a
device incomplete. Instead a database trigger bumps each grant's version and sends `NOTIFY`; the gateway treats the
notification only as a wake-up and reads everything newer than what it has written. A raw SQL fix reaches the devices
too, because no code path can forget the trigger. The outbox remains for one-off jobs that aren't state ("reconcile
now").

**A thin worker process, business rules out of the gateway, log epochs.** Sync logic lives in the supervisor; only
device calls cross into the per-device worker process, which knows neither business rules nor the database. The nightly
recompute is a business rule, so it moved from the gateway to the API. A reset device's log index starting over opens a
new epoch instead of corrupting the pass history.

**The passes table is not partitioned.** Partitioning pays off at tens of millions of rows, which a school of this size
doesn't reach. It would also need a job that opens a new partition every month, and if that job ever failed, that
month's passes could not be written: a new way to get stuck. One table with the right unique key guarantees exactly
what is needed. The stress test with ten years of history at three times the school's size stayed within its limits.

**Device health: five states, a healing order, events and alerts.** State is a pure function in the domain layer, so it
is tested without a database and is the same on every screen. There is one open alert per device and kind; the gateway
closes it itself when the cause is gone, while the operator only marks it as seen.

**A fourth part: the watchdog.** A deliberate exception to "few parts". Windows' service recovery restarts a crashed
process but not one that is running and not answering, and a dead API can't warn anyone. The watchdog is small, has its
own port and page, and also keeps a manual restart button for the staff as a last resort.

**Our own turnstile card, as a driver like any other.** Nothing of the legacy system's hardware stays: every turnstile
gets an ESP32 card of our own, built to the simulator's protocol, so the architecture didn't
change. It reads the students' existing cards, counts a pass only when the arm turns, and enforces once-a-day across
turnstiles between the cards themselves. See [turnstile-card.md](turnstile-card.md).

## Reliability and operations

**Nightly backups with copies and restore tests.** The backup runs inside the API on the virtual clock, so it can be
tested; a missed night is caught up at start-up. Copies go to a second disk and, encrypted, to a cloud folder. The last
good backup is never deleted, however old.

**Term rollover: prepare first, change last.** Six preparation steps only write to a draft term, so the school keeps
running on the old term for as long as preparation takes, and each step can be undone. The switch is one transaction,
right after its own verified backup. Even after the switch, the whole rollover can be cancelled by going back to that
backup, with an audited reason and a clear list of what would be lost.

**No second factor.** The system runs on a closed school network, used by a handful of staff. A second factor cost more
in daily friction than it protected; it was removed in favour of password rules, lockout against brute force, strict
cookies, and sessions re-checked every minute.

## Business rules

**A month's debt starts on the first day eaten.** A student owes a month from the first day they ate in it; a student who
didn't eat at all isn't a debtor, just "unpaid". The desk can choose full month or only the days eaten, the latter with
a reason. The first days of each month are free while families pay, except for those with older unpaid months. A snow day
closed in a paid month becomes a credit on the next one.

**A closed term's debt stays visible and payable.** Closing a term freezes its accounts as they are that day; old debts
stay on the debtors list and can be paid at the desk without the old term's rules running again.

**Pay afterwards, and every pass a meal.** Some people (teachers, staff's children) eat first and pay later: their card
is always open and each day eaten is added to their debt. A second flag lets a teacher treat someone: every pass counts
as a meal, so the turnstile does not apply once-a-day to that card.

**Families are real records.** A guardian is written once, for the family, not for each child. A phone number belongs to
one family, so a sibling registered with a known number joins that family automatically. The system suggests likely
siblings (same guardian name, a rare surname) but never links them by itself. A family can pay for all its children in
one go, with one receipt.

## Migration

**Shadow mode.** Before the switch, Yıldız imports the legacy data, read-only, every day and compares, person by
person, whom the legacy system would have let in with what Yıldız decides. The legacy system's own permission fields
turned out to be unreliable, so its real decision is rebuilt from what it actually wrote to the turnstiles that day.
Every difference must match a known, explained reason; the switch waits for ten school days in a row without an
unexplained one.

**Real-life scenarios shared by tests and demo.** A scenario is a timeline of device steps, desk steps and checkpoints.
The desk steps call the API's real endpoints as a signed-in user, so the acceptance test and the demonstration for the
school staff play the same thing: what the staff see is what was tested.
