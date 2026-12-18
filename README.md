# AutoFollow Studio Local

Your own Instagram follow worker for PR.Social, running entirely on your
own computer or server. No vendor server, no telemetry, no database, no
`npm install` — just Node.js 18 or newer.

> This repository contains the installation guides. The program file is
> delivered to buyers through PR.Social Market.

**Guides / Panduan / Руководства:**
[English](readme/en.md) · [Bahasa Indonesia](readme/id.md) ·
[Русский](readme/ru.md) · [Español](readme/es.md) ·
[Português](readme/pt.md) · [Türkçe](readme/tr.md) ·
[العربية](readme/ar.md) · [हिन्दी](readme/hi.md) ·
[اردو](readme/ur.md) · [বাংলা](readme/bn.md) ·
[Tiếng Việt](readme/vi.md) · [ไทย](readme/th.md)

## Features

- Instagram follow tasks from PR.Social, done automatically (Auto-Pilot)
- Sign in with your PR.Social cookies — no extra account, no API key
- Worker settings: delay speed, action limit per cycle, automatic rest,
  auto-refresh, what to do on failure, restart after rest
- Wallet: PR.Social balance, withdrawal methods, history, withdraw
- Account page with your PR.Social profile and linked Instagram account
- Cookies page: switch the PR.Social account, add Instagram cookies
- Public guide page, easy-to-read activity log
- Interface in 12 languages, following your browser language automatically
- Very light: no dependencies, works on old computers and Android phones
- Responsive design with bottom navigation on mobile

## Platforms

Windows · macOS · Linux · Android (Termux) · Docker · your own server

## Quick start

Unzip the program, open a terminal in its folder, then:

```sh
node server.js
# open http://127.0.0.1:3000
```

Windows: double-click `start-windows.bat`. macOS/Linux: `./start.sh`.
Docker: `docker compose up -d`. Android: see the Termux section in your
language guide above.

## Pages

- `/worker` — Auto-Pilot for Instagram follow tasks, settings, live log
- `/wallet` — PR.Social balance, withdrawal methods, history, withdraw
- `/account` — your PR.Social profile and linked Instagram account
- `/cookies` — replace PR.Social cookies (switch account), add Instagram cookies
- `/guide` — public guide, no sign-in needed
- `/login` — sign in by pasting your PR.Social cookies

## Languages

The interface follows your browser language automatically and can be
switched manually: English, Bahasa Indonesia, Русский, Español,
Português, Türkçe, العربية (RTL), हिन्दी, اردو (RTL), বাংলা,
Tiếng Việt, ไทย.

## Safety

Cookies are stored only in `data/config.json` on your machine (mode 600)
and are sent only to pr.social and instagram.com. The program binds to
`127.0.0.1` by default. If you set `HOST=0.0.0.0` on your own server,
protect it with a firewall or reverse proxy — anyone who can open the
page can use your cookies. Never share your cookies with anyone.

## License

Provided for the buyer's own use. Do not redistribute.
