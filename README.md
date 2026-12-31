# Savings Tracker

A phone-first web app that shows how much money you've kept by not gambling.

> This is a personal side project I built for fun. It's free, isn't monetized, and isn't medical care or treatment. If gambling is causing you harm, free help is available in the US by calling or texting **1-800-MY-RESET**, the [National Problem Gambling Helpline](https://www.ncpgambling.org/help-treatment/).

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

## Product notes

**Problem:** Money you don't gamble is invisible. A loss shows up on a statement, but nothing shows the bets you skipped.

**Who it's for:** Adults who want to gamble less and like seeing progress.

**Goals:** make skipped bets visible, give an urge somewhere to go, and make honest logging feel safe.

**Not goals:** treatment, blocking betting sites, or giving betting advice.

### Key decisions

| Decision | Why | What it costs |
|---|---|---|
| The main number is money kept | Starts with progress, not guilt | It can hide losses, so there's also a Net view |
| Open bets count as lost until settled | Stops a pending bet looking like savings | Net can look worse than it turns out |
| A 15-minute countdown for urges | Puts time between the urge and the bet | No alert at the end, because that needs a server |
| Losses can be logged without hiding | A tracker only helps if it's honest | It relies on people telling the truth |
| Entries stay on the device | Gambling history is sensitive | No sync, so you have to make backups |
| Kind, plain messages, even after a loss | Meant to make honest logging feel safe | Less personality than the joking tone of early versions |

### Background research

- **A pause can lengthen the time away.** In a [2020 experiment with 21,129 online players](https://pmc.ncbi.nlm.nih.gov/articles/PMC9411242), people forced to take a 15-minute break stayed away longer afterward than people given 90 seconds. It did not change how much they bet later, and the gambling operator funded the study.
- **Pauses can backfire.** The same paper describes an earlier study in which longer breaks raised cravings. Here the countdown is optional and shows something to read.

Those studies looked at forced breaks during play, not a timer someone chooses, and this app hasn't been tested as a treatment.

### What I'd measure

- Urges that end without a bet
- People still logging after four weeks
- Whether people keep logging after a loss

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

## License

[MIT](LICENSE). You're welcome to use it, change it and share it.
