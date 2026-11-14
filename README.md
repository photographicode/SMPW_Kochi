# SMPW Kochi — Duty Scheduler

![SMPW Kochi screenshot](docs/screenshot.png)

**Live:** https://photographicode.github.io/SMPW_Kochi/

A phone-first web app that lets volunteers in Kochi book public-witnessing cart shifts, and lets overseers run the schedule.

## Features

- **Phone login** for volunteers; separate overseer/admin login
- **30-day date carousel** with every duty station, shift and slot for the chosen day
- **Regular and standby places** per slot, with limits set by the admin
- **Live sync** — bookings update on every open phone in real time (Supabase realtime)
- **Offline cache** — the last schedule stays visible without a connection
- **Admin tools** — add duty stations with map links, set shifts, manage contacts
- **One-click WhatsApp** — copy a day's summary or message a volunteer
- **Schedule converter** (`converter.html`) — turns an existing spreadsheet roster into app data

## Stack

Single-file HTML + Tailwind CSS + vanilla JavaScript, Supabase (Postgres, RPCs, realtime), hosted on GitHub Pages. Built with AI-assisted development (Claude).

## Run

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
```
