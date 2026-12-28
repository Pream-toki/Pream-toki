# Hey, I'm Pream

I'm a freshman at Kasem Bundit University studying Digital Technology
Innovation. I'm teaching myself to code with Python — mostly by picking
random ideas out of my head and trying to build them, even if they don't
always come out finished.

## Things I've tried so far

- **PC Observatory** — a Windows desktop app that watches my own PC: live
  CPU/RAM/network charts, what's installed, my scripts and scheduled tasks,
  and what changed since my last snapshot. PySide6 + SQLite + psutil. My
  biggest project so far.
- **Travel planner** — a Flask web app where you can search flights by city.
  My first actual web app.
- **Telegram auto-reply bot** — a bot that answers questions about a shop
  (prices, hours, delivery) and collects bookings. Works with Myanmar text too.
- **Hand-gesture meme detector** — webcam + OpenCV + MediaPipe. Make a hand
  sign and get a meme back.
- **Threaded SSH login tester** — I built this to understand how threading
  and queues work (paramiko + threads).
- **My fun python project** — my scratch repo. Mostly empty, lots of plans.
- **SOC incident report** — I got hit by a fake CAPTCHA page that made me run an
  infostealer on my own PC. Instead of panicking I investigated it like a SOC analyst:
  attack timeline, how the malware worked, what it stole, and how I cleaned it up.
  My first real security write-up.
- **Water tracker** — an Android app to log drinking water, from the app itself,
  a home screen widget, or a notification. My first try at Kotlin + Jetpack Compose.
- **airgorah on Windows** — a Wi-Fi auditing app that only runs on Linux. I got
  it running on Windows inside a small Kali WSL2 setup, with its window on my
  desktop. Later I built a bootable Debian 13 live USB with persistence as the
  free route, because the laptop's built-in Wi-Fi card can't be seen from WSL.
  My first time digging into WSL, usbipd and partition tables.
- **Bun's birthday board** — a messy paper board website I made for a friend's
  birthday. Friends open the link and stick notes on it, anonymous or signed,
  photos allowed, and only the admin pin can move papers. Cloudflare Worker +
  D1 + R2.
- **Servo** — a browser engine written in Rust. I built it from source on Windows and it
  actually loads pages (slowly, mine is a debug build). First time I had to fight a real
  compiler toolchain instead of `pip install`.
- **Portal Keeper** ([repo](https://github.com/Pream-toki/portal-keeper)) — a tiny
  Windows tray app in Rust plus an Android app that signs me back into the campus
  Wi-Fi login page in the background, so downloads and calls don't die when the
  portal kicks me out. It reads which network I'm on and picks that account by itself.
- **Bangkok Drive** — an online Bangkok driving game: real OpenStreetMap buildings
  and roads, a Three.js client, and a small Node server that I load-tested with 50
  fake players. Built to run for ฿0 a month, so it's not up on the internet yet.
- **Trailbook** — a local web app that turns my camera roll into a map and a printed
  photo book. It reads the date and GPS from each photo's EXIF, groups them into
  stops, and never uploads anything. Vite + MapLibre.
- **Messenger bot for a school** ([repo](https://github.com/Pream-toki/messenger-bot)) —
  a 24/7 Burmese Facebook Messenger bot for PO Smart Education (GED and Pre-GED
  classes). Cloudflare Workers + D1 + KV, Gemini with a Groq fallback, a Telegram
  admin bot, and exact answers for phone, timetable and price questions so the model
  can't make things up. My first thing actually running for real users.
- **Sculta kit** — I tried Sculta, a 3D modeling engine written in Rust that you
  drive from the command line (CLI, MCP and WASM). I set it up with one `npx`
  command, exported a test box to a `.glb` file with a preview image, and kept
  the examples I tried in a small kit.
- **Rush** — a Windows computer agent in Rust. Hold F8 and talk (or type a task),
  it looks at my screen, asks a vision model what to do, then clicks and types for me.
  One small exe, not Electron.
- **AI Reel Studio and my 3D shorts** — a one-command pipeline (Remotion + edge-tts +
  ffmpeg) that turns a script into a captioned vertical video with voice, music and
  sound effects. I used it, plus Blender and Three.js versions, to make short 3D
  cartoon stories: a true-crime one about the man who stole the Mona Lisa, Burmese
  history ones about the white elephant and Queen Shin Sawbu, a KBU first-week story,
  an exam-day chain story, and a comedy called "I waved at a stranger... and ended up
  at his birthday". A few are in English and a few in Burmese.
- **IG Shorts** — a 60-second vertical video I made with Remotion: Myanmar
  script, Burmese voiceover, captions, and four 3D scenes built in code
  (Three.js).
- **Bolt** — an 8-second 3D film drawn in shaders: a small dock robot lifts his
  lantern and the sea lights up in answer. I made it to try out a film-director skill.
- **Language table (unfinished)** — a little Kaggle helper and a 117-language table of
  "I love you" phrases. Still missing the ISO 639-2 codes and language families; the
  notes are sitting in my projects folder.
- **Aurora focus timer** — a small focus timer I built with Rune, a new Rust framework
  that draws its UI on the GPU. Drifting aurora lights, a glass card, a 60-dot progress
  ring, and 25/5/15 minute modes. A quick test to see if Rune is good for native tools.

## What I'm learning

Python, Flask, OpenCV, PySide6, git, threading, a bit of Rust — and lately a lot
of JavaScript (Node, Three.js, Remotion) and Blender for 3D. Really just whatever
the current project needs. My code is messy and I still google basic stuff every
day, but it works a little more often than it used to.

Lately I've been leaning into security stuff. My own PC got hit by an
infostealer through a fake CAPTCHA page, and instead of just reinstalling I
went down the rabbit hole: reading the logs, rebuilding the attack timeline,
hunting for persistence, writing it all up. That investigation is on my profile
now, and it's probably the direction I want to go after graduation.

## Elsewhere

When I'm not coding I'm probably playing games or watching anime 
Everything here is me learning in public. If you have advice — or want to
talk about tech, games, or anime — feel free to say hi.
