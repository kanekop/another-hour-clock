# Another Hour Clock

> The last hour of every day belongs to you.
> The rest flows a little faster.

**Another Hour** is a philosophical reframing of the 24-hour day.
**Another Hour Clock** is its reference implementation — a single HTML file.

[**▶ Try it now**](https://kanekop.github.io/another-hour-clock/)
&nbsp;·&nbsp;
[Read the spec](spec/another-hour-clock-spec-v2.5.md)
&nbsp;·&nbsp;
[Trademark policy](TRADEMARK.md)

---

## The concept

Every day, we live by a clock that doesn't quite belong to us — meetings,
deadlines, notifications, the relentless pressure of "the schedule."

Another Hour proposes a small, structural change:

- **Compressed Period** (00:00 – 23:00 real time, 23 hours)
  The 24-hour rhythm of life is compressed into 23 real hours.
  Time flows about **4.3% faster** than usual. This is the time you spend
  doing what the world asks of you.

- **Another Hour** (23:00 – 24:00 real time, 60 minutes)
  The hands jump to 1:00 and begin to run **backward**, rewinding from
  1:00 to 0:00 at natural speed — as if winding the spring for
  tomorrow's clock. This hour is **yours**. Read a book, take a walk,
  sit in silence. Nothing is owed.

That's the entire concept. No settings, no customization, no modes.
Just a different way of looking at the day.

---

## How it works (technical)

- Real time **00:00 → 23:00** is rescaled by a factor of **24/23 ≈ 1.04348**
- So at real **12:00**, your clock shows **~12:31**
- At real **23:00**, the hands jump to **1:00** and rewind at natural speed
- At real **24:00**, they land exactly on **0:00** — seamlessly aligned
  with the start of the new day

The full specification is in [spec/another-hour-clock-spec-v2.5.md](spec/another-hour-clock-spec-v2.5.md).
It describes the design rationale, algorithms, edge cases, and test cases
in detail. The spec is platform-agnostic — you can implement it in any
language for any device.

---

## How to use this clock

### Option 1 — Just open it in your browser

[**https://kanekop.github.io/another-hour-clock/**](https://kanekop.github.io/another-hour-clock/)

The clock runs entirely in your browser, using your device's local time.
Whether you're in Tokyo, Vancouver, Berlin, or anywhere else, Another Hour
will begin at **23:00 your local time** and end at midnight.

### Option 2 — Download and run offline

Save `index.html` to your computer and open it. It works without
an internet connection (after the first load, fonts are cached).

### Option 3 — Run it on a dedicated device

This single HTML file is enough to turn any of these into an Another Hour
clock:

- An old tablet or phone (browser in fullscreen)
- A Raspberry Pi with a display (`chromium --kiosk file:///path/to/index.html`)
- Any always-on screen you own

---

## What's in this repository

**The entire clock is a single file: `index.html`.**

```
another-hour-clock/
├── index.html                 ← The clock itself. Open this in any browser.
├── README.md                  This file
├── LICENSE                    MIT License (code is free to use)
├── TRADEMARK.md               How the names can be used
└── spec/
    └── another-hour-clock-spec-v2.5.md   Full specification
```

That's it. No build step, no dependencies, no package manager.
About 370 lines of HTML, CSS, and JavaScript in one file.

---

## For developers

The code is **MIT licensed**. Use it, modify it, fork it, build on it.

The implementation in `index.html` is intentionally simple:

- One file, no dependencies (Google Fonts is the only external resource)
- About 370 lines total (HTML + CSS + JS)
- The time calculation lives in pure functions you can lift into any project
- CSS variables make recoloring trivial

If you want to build your own version — for a smartwatch, a desktop app,
a phone app, a physical clock, a Twitter bot, a Slack integration, an
e-ink display, anything — the [spec](spec/another-hour-clock-spec-v2.5.md)
gives you everything you need.

---

## Naming and trademark

"Another Hour" and "Another Hour Clock" are held as **defensive
trademarks** — held only to prevent anyone from monopolizing them.

You are encouraged to:

- Build "Another Hour Watch", "Another Hour Bot", "Another Hour [anything]"
- Reference the name freely in writing, products, and conversation
- Fork this code and keep the name

Please see [TRADEMARK.md](TRADEMARK.md) for the full policy.

In short: **use the name. Build things. Just don't try to own it.**

---

## Origin

Another Hour was conceived in 2025 by **Yoshimune Kaneko** (kanekop) in
Tokyo, Japan, as a personal response to the rigidity of the 24-hour day.

The first public reference implementation was released in May 2026.

If this idea resonates with you, the best thing you can do is **use it,
share it, and build on it**. The concept only becomes real when other
people start living it.

---

## Contact

- GitHub Issues: for questions, bug reports, ideas
- Trademark questions: open an issue, we default to "yes"

---

*Another Hour™ — The last hour is yours.*
