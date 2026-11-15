# THE MARS TOSS — VIP Telegram Landing Page

A single-page, mobile-first landing page that invites visitors to join THE MARS TOSS VIP Telegram channel. It has a gold-and-obsidian look, a pulsing "Join Now Telegram" button and a 15-second countdown ring that sends visitors to Telegram automatically.

## Key technologies
- Plain HTML, CSS and vanilla JavaScript (no framework, no build step)
- Google Fonts (Cinzel, Plus Jakarta Sans)
- Meta Pixel: tracks `PageView` on load and `Lead` on redirect (from a button click or the timer)
- Hosted on Netlify as static files from `public/`

## Run locally
Open `public/index.html` in a browser, or run:

```bash
netlify dev --port 8889
```

## Editing
- Telegram invite link: `telegramUrl` in the script, plus the button's `href`
- Countdown length: `totalSeconds`
- Meta Pixel ID: the two `fbq('init', …)` / noscript references
