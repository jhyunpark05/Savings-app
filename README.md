# Savings Tracker

A phone-first web app that shows how much money you've kept by not gambling.

**[Open the live app](https://jhyunpark05.github.io/Savings-app/)** (best on a phone)

| Home | Activity | Log an urge |
|---|---|---|
| ![Home screen with the running total](docs/home.png) | ![Activity screen with the savings chart](docs/activity.png) | ![Log an urge screen](docs/urge.png) |

*Screenshots use made-up sample data.*

## What it does

- **Running total** of money kept, with a net view that subtracts losses
- **Log an urge**, then "sweat it out" with a 15-minute countdown
- **Weekly chart** of money saved against money gambled
- **Daily and weekly reflections**, saved in a diary
- **Backup and restore** using a file you control

## Privacy

Entries stay in your own browser. There is no account, server, analytics or third-party script. Anyone who opens the link starts with an empty app and can't see anyone else's entries.

## How it's built

- Plain HTML, CSS and JavaScript, with no frameworks or build step
- IndexedDB for on-device storage
- Service worker and web manifest, so it installs to the Home Screen and works offline
- Hand-drawn SVG chart, with no chart library
- Strict Content Security Policy that blocks outside scripts
- Hosted on GitHub Pages

## Run it yourself

Download the code, then run this in its folder:

```
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Install on iPhone

Open the live app in Safari, tap **Share**, then **Add to Home Screen**. Always open it from that icon, because Safari tabs keep a separate copy of your data.
