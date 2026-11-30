# YTK-1: our own turnstile card

[← Back to the overview](../README.md)

Yıldız doesn't keep anything of the legacy system's hardware. Each turnstile gets **YTK** (Yıldız Turnike Kartı), a
board of our own: an ESP32, a 125 kHz reader in our own reader box (students keep their existing cards), a relay, an
opto-isolated input and a real-time clock. Every behaviour that matters (validity dates, once a day across turnstiles,
what counts as a pass, what happens when the log is full) is a design decision, documented and tested, rather than
something to discover in a closed device.

> Status: the firmware is written and tested on the PC and on a bench board, and the gateway already manages cards,
> their health and their firmware updates. The school's printed board, the reader box and the turnstile wiring are next.

## Built to the simulator's contract

YTK is one implementation of the gateway's `IDeviceDriver`. It speaks the same HTTP/JSON protocol as the simulator
(`/devices/{name}/info|users|logs|config|clock`), plus a per-device key, so the gateway's architecture, worker processes
and healing ladder were done and tested before the first card existed.

```mermaid
flowchart LR
  GW["Yildiz.Gateway<br/>YtkDriver (worker process)"] -- "HTTP + device key" --> Y1["YTK T1"]
  GW --> Y2["YTK T2"]
  GW --> Y3["YTK T3"]
  Y1 <-. "signed UDP multicast<br/>'passed today'" .-> Y2
  Y2 <-.-> Y3
  Y1 <-.-> Y3
  R["125 kHz reader"] --> Y1
  Y1 -- "relay: open pulse" --> T["Turnstile controller"]
  T -- "passage complete<br/>(optocoupler)" --> Y1
```

## The project's rules, on a microcontroller

1. **The card decides.** The path from card read to relay never waits for the network, the server or a flash write. The
   user list is in RAM; a decision takes well under 50 ms.
2. **Desired state.** No command queue on the card; every write from the gateway is idempotent.
3. **A hung part only hurts itself.** Reading, deciding, the turnstile, storage and networking are separate FreeRTOS
   tasks, each under the task watchdog, talking only through queues. If networking locks up, cards are still read,
   the turnstile still opens, the log is still written.
4. **It watches itself.** Boot reason, uptime, last reader activity, supply voltage, flash wear, clock validity and a
   silent passage signal are reported on `/health`, and the gateway turns them into alerts.
5. **Few parts.** No cloud, no MQTT, no broker.

## A pass counts when the arm turns

A typical reader writes "passed" as soon as a card is accepted, so a student who turns back without passing has eaten
for the day. YTK reads the turnstile's own "passage complete" signal: if the arm doesn't turn within the window, the
read is logged as *accepted, not passed* and the once-a-day right is not used up.

## Once a day, across turnstiles, without a server

A student who passed at one turnstile can't pass at another the same day, even with the server off. Each card announces
its passes to the others over UDP multicast, signed with HMAC-SHA256 and recognised by boot id so it ignores its own
messages. Unsent announcements are queued and retried; peers ask each other every five minutes. On boot, "who passed
today" is rebuilt from the card's own log, so no extra state file exists.

## Storage that survives a power cut at any byte

- Every user change is appended to a CRC-protected, sequence-numbered journal *before* the card answers `204`; a `204`
  means the write is durable. The journal is compacted into one of two snapshot slots, with the header written last.
- Pass logs live in a ring of flash sectors, about 20,000 records; when full, the oldest sector goes, never the newest
  event. The log index never repeats or goes back, power cut or not.
- All records are 32 bytes on 16-byte boundaries with a format version, so flash encryption can be switched on without
  changing the format, and an unknown format is reported rather than misread.
- The **host tests cut the power at every byte of every write**, about 30,000 cases: a half-written record is skipped
  and its slot never reused, a snapshot interrupted mid-write leaves the old one valid, and a lost user table makes the
  card come up empty and report it, so the gateway rewrites everyone.
- The relay is driven before the log is written, and flash erases stop when the supply starts to drop.

## Clock

A DS3231 with a coin cell keeps time through power cuts. The gateway sets the clock nightly and on connect, and the card
writes it to the DS3231. A card whose clock was never set flags it on every log entry, and the gateway dates such reads
by when it pulled them.

## Over-the-air updates with rollback

The gateway can push new firmware to a card (from a screen in the app). The image is checked before it is accepted; the
card boots into the new slot on trial and keeps it only after it talks to the gateway again. A crash, or ten minutes
without an answer, rolls it back to the previous image. A trial image may not change the storage format. Update
progress (`pending → sending → restarting → done | rolled_back | refused | failed`) is shown on the device panel.

## Set up without recompiling

Name, keys, Wi-Fi, peer key, card format, reader type and passage signal are stored in the card's NVS and set from a
serial console. The card announces itself as `ytk-<name>.local` on the network.

## How it's tested

- The decision rules, record formats, journal, log ring, peer protocol, setup console and firmware image checks are a
  hardware-free C++ library, compiled and tested on the PC.
- An **emulator** runs the same core on a PC and serves the same HTTP API, so the gateway's device contract tests run
  against it; two emulators test the peer protocol.
- The school's real-life scenarios (a whole term, bad days included) run against three emulators in Docker.
- On the bench: an ESP32-WROOM-32U, an RC522 reader standing in for the 125 kHz one, a DS3231, a relay, LEDs and a
  buzzer. There is no screen by design: the card says what it decided with light and sound (each decision has its own
  rhythm), and the serial console gives the details at the desk.
