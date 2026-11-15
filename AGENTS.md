# AGENTS.md

## Architecture
A static, single-file landing page. There's no framework, bundler or server code.

- `public/index.html`: all markup, styles (inline `<style>`) and script (inline `<script>`)
- `netlify.toml`: publishes `public/` with no build command

## Conventions and decisions
- Keep everything in one HTML file to keep load time on mobile ad traffic as low as possible.
- The page was supplied by the owner and is published as-is. Don't redesign it or change copy, links or pixel IDs unless asked.
- The Telegram URL appears twice (the button `href` and `telegramUrl` in JS). Keep both in sync.
- The Meta Pixel `Lead` event fires once per visit, before the redirect (`leadFired` guard).
- The page uses `overflow: hidden` on html/body because the layout is meant to fit one mobile viewport.
