# Fitness — Garage Strength & Daily Stretch

A calm, zero-clutter, single-file web app for sustainable home-garage strength training and daily postural mobility — live at **[fit.jonriggert.com](https://fit.jonriggert.com)**.

Built for real life (and an ADHD brain): no accounts, no subscriptions, no social feeds, no streak guilt, and no endless menus. Tap a single garage NFC sticker, do ~16 minutes of strength or ~5 minutes of mobility, and walk back inside feeling better than when you walked out.

![Workout B View](docs/workout.png)

---

## Design Philosophy & Behavioral Logic

Most fitness apps optimize for intensity, data overload, and daily streaks — which makes them brittle the first time life gets busy. This app is built around a different set of rules:

* **The `4 · 4 · 4` Constraint:** Strictly 4 daily stretches (~5 min), 4 lifts in Workout A (~16 min), and 4 lifts in Workout B (~16 min) — 12 total moves, zero extra-drills drawers, zero decision fatigue.
* **Refreshing-First Training:** Every set aims to leave **2–3 smooth reps in reserve** (~7/10 effort). The goal is energy, longevity, and a pain-free frame — not grinding to failure.
* **Point-of-Action Cue (Single NFC Tag):** Opening `https://fit.jonriggert.com/?nfc=1` (via an iPhone Apple Shortcuts NFC automation on the garage wall) skips navigation and lands directly on tonight's turn (**Workout A**, **Workout B**, or **5-Min Stretch**).
* **Built-In Bad-Day Versions:** Every routine includes a 1-tap minimum effective dose (**Bad Day · Pair 1 Only ~7 min** or **2-Min Quick Reset**) because *something beats nothing* on low-energy days.
* **Messy Continuity (Zero Streak Shame):** The **30-Session Scoreboard** counts total sessions completed — missed days never reset you to Day 1. Comeback speed matters more than perfection.
* **Approachable Progressions:** Equipment-aware `[−]/[+]` steppers (matching Bowflex 552 dumbbell increments, adjustable kettlebell weights, and TRX floor marks) use double progression (8–12 reps) plus natural skill graduations (e.g., *Floor Glute Bridge → Dumbbell RDL* once 35+ lb feels easy).

![Progress & 30-Session Scoreboard](docs/progress.png)

---

## The Program

**Equipment:** Adjustable dumbbells (Bowflex 552 increments), adjustable kettlebell, TRX suspension straps, flat bench, and a doorway/wall.

### Workout A (~16 min · 2 Supersets)
* **Pair 1 (`3 sets`):** Dumbbell Bench Press + TRX Low Row
* **Pair 2 (`3 sets`):** TRX Squat to Bench + Dumbbell Bicep Curls

### Workout B (~16 min · 2 Supersets)
* **Pair 1 (`3 sets`):** Neutral-Grip Scaption Press + TRX Face Pull
* **Pair 2 (`3 sets`):** Floor Glute Bridge *(graduates to Dumbbell RDL)* + Kettlebell Suitcase Carry (`30s`/hand)

### Daily 5-Minute Postural & Trap Reset
1. **Couch / Bench Hip-Flexor Stretch** (`40s` per side)
2. **Open Book T-Spine Rotation** (`3` slow sweeps per side, `5s` exhale)
3. **Doorway Pec Opener** (`2 × 30s`)
4. **Scapular Wall Slides** (`8` slow reps with `3s` top hold)

---

## Technical Architecture

* **Zero Dependencies:** One self-contained `index.html` (vanilla HTML, CSS, and JavaScript) — no frameworks, no bundler, no backend servers, no tracking.
* **Matched `Start ↔ Finish` Visuals:** 24 matched 4:3 garage frames (`images/*_a.jpg` & `*_b.jpg`) that calmly crossfade every 2.5 seconds (tap any frame to pause/toggle; respects `prefers-reduced-motion`; supports optional looping `.mp4` drop-ins).
* **Guided Timer & Calm Audio:** Full-screen guided mode with Web Audio synthesized singing-bowl chimes, optional voice cues (`speechSynthesis`), live weight/rep steppers, and Screen Wake Lock so your phone stays awake between sets.
* **Local-First Persistence + Cloudflare Sync:** Automatic `localStorage` saving with optional multi-device sync via a private Cloudflare Worker + KV (`fit-api.jonriggert.com`), plus 1-tap JSON Export/Import backup and native Light/Dark/Auto theming.
* **Hosting:** Static GitHub Pages behind Cloudflare DNS.

---

## Using It Yourself

1. Fork or clone this repository and enable **GitHub Pages** on `main` (`/ (root)`).
2. *(Optional)* Create an iPhone **Shortcuts Personal Automation** triggered by a garage NFC sticker with the **Open URLs** action pointing to `https://<your-site>/?nfc=1`.
3. Customize the `EX`, `WORK`, and `START` objects in `index.html` to match your own equipment and starting weights.
