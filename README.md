# AutoFollow Studio Local

Your own Instagram follow worker for PR.Social, running entirely on your
own computer, phone, or server. No vendor server, no telemetry, no
database, no API key, no license check, no `npm install` — just
Node.js 18 or newer and your own cookies.

**Guides / Panduan / Руководства:**
[English](readme/en.md) · [Bahasa Indonesia](readme/id.md) ·
[Русский](readme/ru.md) · [Español](readme/es.md) ·
[Português](readme/pt.md) · [Türkçe](readme/tr.md) ·
[العربية](readme/ar.md) · [हिन्दी](readme/hi.md) ·
[اردو](readme/ur.md) · [বাংলা](readme/bn.md) ·
[Tiếng Việt](readme/vi.md) · [ไทย](readme/th.md)

## Preview

Screenshots use sample/demo data.

**Worker (desktop)** — balance, tasks, Auto-Pilot control, settings, log.

![Worker desktop](screenshoot/worker-desktop.svg)

**Worker (mobile)** — bottom navigation on phones.

![Worker mobile](screenshoot/worker-mobile.svg)

**Wallet** — balance, withdrawal methods, history.

![Wallet desktop](screenshoot/wallet-desktop.svg)

**Account** — PR.Social profile and linked Instagram account.

![Account desktop](screenshoot/account-desktop.svg)

**Login** — sign in with PR.Social cookies, guide button included.

![Login desktop](screenshoot/login-desktop.svg)

**Cookies (mobile)** — switch PR.Social account, add Instagram cookies.

![Cookies mobile](screenshoot/cookies-mobile.svg)

**Connect Instagram popup** — closable, with a banner until connected.

![Instagram popup mobile](screenshoot/popup-mobile.svg)

**Guide (desktop)** — detailed, to-the-point help in your language.

![Guide desktop](screenshoot/guide-desktop.svg)

**Guide (mobile)**

![Guide mobile](screenshoot/guide-mobile.svg)

## Contents

1. [What this program does](#1-what-this-program-does)
2. [Features](#2-features)
3. [Requirements](#3-requirements)
4. [File tree](#4-file-tree)
5. [Installation](#5-installation)
6. [First run, step by step](#6-first-run-step-by-step)
7. [Getting your cookies](#7-getting-your-cookies)
8. [Pages explained](#8-pages-explained)
9. [Worker settings explained](#9-worker-settings-explained)
10. [Status and log messages](#10-status-and-log-messages)
11. [Wallet and withdrawals](#11-wallet-and-withdrawals)
12. [Switching accounts, removing cookies, signing out](#12-switching-accounts-removing-cookies-signing-out)
13. [Language](#13-language)
14. [Backup and moving to another device](#14-backup-and-moving-to-another-device)
15. [Updating to a new version](#15-updating-to-a-new-version)
16. [Stopping and uninstalling](#16-stopping-and-uninstalling)
17. [Safety and privacy](#17-safety-and-privacy)
18. [Troubleshooting](#18-troubleshooting)
19. [FAQ](#19-faq)
20. [License](#20-license)

## 1. What this program does

AutoFollow Studio Local takes Instagram follow tasks from PR.Social,
follows the target account using your Instagram cookies, waits a natural
random delay, confirms the task with PR.Social, and collects the reward
into your PR.Social balance. It repeats this automatically (Auto-Pilot)
until you stop it, the tasks run out, or a safety limit makes it rest.

Everything runs on your own machine. The program only talks to two
places: **pr.social** (tasks, balance, withdrawals) and
**instagram.com** (the follow action). There is no seller server, no
telemetry, no version check, and no API key. Instagram is the only
supported network.

## 2. Features

- Auto-Pilot for Instagram follow tasks, one task at a time
- Sign in by pasting your PR.Social cookies — no extra account
- Worker settings: delay speed (5 presets), action limit per cycle,
  automatic rest, auto-refresh, failure handling, restart after rest
- Live balance, today's earnings, under-review and paid-out totals,
  available task count, plain-language activity log with search
- Wallet: balance, withdrawal methods with minimums, saved addresses,
  withdrawal form, and history
- Account page: PR.Social profile and linked Instagram account
- Cookies page: switch the PR.Social account, add/remove Instagram cookies
- Public guide page that works without signing in
- Interface and log in 12 languages, following your browser language
- Very light: zero dependencies, no build step, works on old computers
  and Android phones (Termux)
- Responsive design; bottom navigation on mobile

## 3. Requirements

- **Node.js 18 or newer** (free from https://nodejs.org) — or Docker,
  which needs no Node.js on the host
- A PR.Social account with an Instagram account linked on pr.social
- Instagram cookies from the same Instagram account that is linked
- About 1 MB of disk space; very little RAM and CPU

No `npm install`, no database, no configuration files to edit.

## 4. File tree

After unzipping, the program folder looks like this:

```text
autofollow-studio-local/
├── README.md               This guide (English)
├── package.json            Program name, version, Node.js requirement
├── server.js               The whole local web server — start this file
├── start-windows.bat       Windows: double-click to start
├── start.sh                macOS / Linux: run ./start.sh to start
├── Dockerfile              Recipe for building the Docker image
├── docker-compose.yml      One-command Docker start (data kept in ./data)
├── .gitignore              Keeps your data/ folder out of git
├── lib/                    Program logic (do not edit)
│   ├── core.js             PR.Social + Instagram requests, cookie parsing
│   ├── worker.js           Auto-Pilot loop, delays, rests, safety limits
│   ├── store.js            Reads/writes data/config.json
│   ├── i18n.js             Language detection and translation loading
│   └── locales/            Interface + log texts, one file per language
│       ├── en.json  id.json  ru.json  es.json  pt.json  tr.json
│       └── ar.json  hi.json  ur.json  bn.json  vi.json  th.json
├── public/                 The web interface shown in your browser
│   ├── index.html          Page shell
│   ├── app.js              Interface logic (worker, wallet, account, …)
│   └── style.css           Styling (dark theme, responsive, bottom nav)
├── readme/                 This guide translated, one file per language
│   ├── en.md  id.md  ru.md  es.md  pt.md  tr.md
│   └── ar.md  hi.md  ur.md  bn.md  vi.md  th.md
├── tests/
│   └── app.test.js         Automated tests (node --test tests/app.test.js)
└── data/                   Created automatically on first run
    └── config.json         YOUR cookies, settings, language (mode 600)
```

The only file that contains your secrets is `data/config.json`. Back it
up to move to another device; delete it to remove everything (see
sections 14 and 16). Never share it with anyone.

## 5. Installation

### 5.1 Windows

1. Install Node.js 18+ (LTS) from https://nodejs.org, accepting defaults.
2. Unzip the program anywhere, for example `C:\autofollow-studio-local`.
3. Double-click **`start-windows.bat`**. A black window opens and stays
   open — that is the program running. Do not close it while working.
4. Open **http://127.0.0.1:3000** in your browser.

If Windows SmartScreen or your antivirus asks, allow it: the program is
just Node.js running `server.js` from the folder you unzipped.

### 5.2 macOS

1. Install Node.js 18+ (LTS) from https://nodejs.org.
2. Unzip the program, open **Terminal**, and go to the folder:
   `cd ~/Downloads/autofollow-studio-local` (adjust the path).
3. Run `./start.sh` (or `node server.js`).
4. Open **http://127.0.0.1:3000** in your browser.

If macOS blocks `start.sh` ("permission denied"), run
`chmod +x start.sh` once, or simply use `node server.js`.

### 5.3 Linux

1. Install Node.js 18+ with your package manager or from nodejs.org.
   Check with `node --version` — it must print v18 or higher.
2. Unzip, open a terminal in the folder, run `./start.sh` or
   `node server.js`.
3. Open **http://127.0.0.1:3000**.

To keep it running after closing the terminal, use `screen`, `tmux`, or
a systemd service that runs `node server.js` in the program folder.

### 5.4 Android (Termux)

1. Install **Termux** (F-Droid version is recommended).
2. In Termux run:

   ```sh
   pkg update && pkg install nodejs unzip
   unzip autofollow-studio-local.zip
   cd autofollow-studio-local
   termux-wake-lock
   node server.js
   ```

3. Open **http://127.0.0.1:3000** in your phone browser.
4. Keep Termux open while the worker runs. `termux-wake-lock` stops
   Android from freezing it; also turn off battery optimization for
   Termux in Android settings. Stop with **Ctrl+C** in Termux.

### 5.5 Docker

With Docker you do not need Node.js on the host:

```sh
docker compose up -d
# open http://127.0.0.1:3000
```

Your cookies and settings live in `./data` on the host (mounted into
the container), so they survive container rebuilds. Stop with
`docker compose down`. The compose file binds only to `127.0.0.1` by
default; removing that prefix exposes the page to your network — only
do that behind a firewall or reverse proxy (see section 17).

### 5.6 Your own server (VPS / cloud)

Install Node.js 18+, unzip, and run:

```sh
HOST=0.0.0.0 PORT=3000 node server.js
```

`PORT` changes the port (default 3000). `HOST=0.0.0.0` makes the page
reachable from other devices. **Warning:** anyone who can open the page
can use your cookies and withdraw your balance. Protect it with a
firewall, a reverse proxy with HTTPS and authentication, or an SSH
tunnel (`ssh -L 3000:127.0.0.1:3000 user@server`, then keep the default
`HOST`). The SSH tunnel is the safest option.

## 6. First run, step by step

1. Start the program (section 5) and open http://127.0.0.1:3000.
2. You land on **Sign in** (`/login`). If you want to read first, press
   the guide button — `/guide` is public and needs no sign-in.
3. Paste your **PR.Social cookies** (section 7) and press **Sign in**.
   The program checks them only with PR.Social and stores them locally
   in `data/config.json`.
4. A popup says **Connect Instagram first** if Instagram cookies are
   missing. Press **Add Instagram cookies** to go to `/cookies`, or
   close the popup with **×** / **Later** — a banner then stays on the
   Worker page until Instagram is connected.
5. On `/cookies`, paste your **Instagram cookies** and save. No username
   check is done; only the required cookie keys must be present.
6. Go to **Worker** (`/worker`), make sure **Auto** is on for Instagram,
   and press **Start Auto-Pilot**. Watch the activity log: task taken →
   followed → waiting → confirming → done, with rewards adding up.
7. Press **Stop worker** any time. It finishes the current step safely
   instead of cutting a task in half.

## 7. Getting your cookies

Cookies are the login session your browser already has. This program
uses them instead of your password, so you never type a password here.

### On a computer

1. Install a cookie-export extension in your browser, for example
   **Cookie-Editor** or **EditThisCookie**.
2. Open **pr.social**, sign in, and make sure it is the right account.
3. Click the extension icon and **Export** (JSON format). The cookies
   are copied to your clipboard.
4. Paste them into this program (Sign in page for PR.Social).
5. Repeat on **instagram.com** with the Instagram account that is
   linked on PR.Social, and paste into the Instagram box on `/cookies`.

### On a phone

Use a browser that supports extensions (for example Quetta, Kiwi, or
Mises), sign in to pr.social and instagram.com there, export with the
cookie extension, and paste the same way. Being signed in to the
Instagram **app** is not enough — the cookies must come from a browser
session.

### Accepted formats and required keys

- JSON export from a cookie extension, **or** the raw Cookie header text
  (`name=value; name2=value2; …`). Both work for both sites.
- PR.Social cookies must contain **`token`** (usually also `kd`, `door`).
- Instagram cookies must contain **`sessionid`**, **`csrftoken`**, and
  **`ds_user_id`**.
- Paste each site's cookies into its own box — Instagram cookies do not
  work for PR.Social and the other way around.

Cookies expire when you sign out on the site, change your password, or
after some weeks. When that happens, export fresh cookies and paste
them again (section 12). Never share cookies with anyone: they are as
powerful as your password.

## 8. Pages explained

- **`/login` — Sign in.** Paste PR.Social cookies to sign in. Contains a
  button to the public guide. If PR.Social cookies are already saved,
  you are taken straight to the Worker page.
- **`/worker` — Worker.** The main page. Balance, today's earnings,
  under-review and paid-out totals; how many Instagram follow tasks are
  available now; the Auto-Pilot control card (Auto on/off, Reset,
  restart-after-rest, Start/Stop); all worker settings; recent tasks;
  and the live activity log with search and clear. If Instagram is not
  connected, a popup (closable with ×) and a permanent banner remind you.
- **`/wallet` — Wallet.** PR.Social balance, withdrawal methods with
  their minimums and fees, your saved addresses, the withdrawal form,
  and transaction history. See section 11.
- **`/account` — Account.** Your PR.Social profile (username, balance,
  statistics) and the Instagram account linked on PR.Social. Use it to
  confirm you signed in with the right account.
- **`/cookies` — Cookies.** Replace the PR.Social cookies (this switches
  the account the program works for; the worker stops first), and
  add/replace/remove the Instagram cookies. Saved cookie values are
  never shown back — only whether they are installed.
- **`/guide` — Guide.** Step-by-step help inside the program, in your
  language. Public: it opens without signing in.

On mobile, navigation is a bottom bar; on desktop, a sidebar. The
language picker and Sign out are at the top.

## 9. Worker settings explained

Settings save automatically when changed. Delay speed can only be
changed while the worker is stopped.

- **Auto (Instagram card)** — on/off switch for Instagram automation.
  Auto-Pilot can only start while Auto is on. Turning it off stops
  Instagram work.
- **Reset** — resets the action counter of the current cycle to 0, so
  the next automatic rest comes later. Use sparingly; rests protect
  your account.
- **Start again automatically after the rest ends** — when a rest or
  cooldown finishes, start the worker again by itself. Off by default:
  after a long rest the worker stays off until you press Start.
- **Delay speed** — the random pause used twice per task (after the
  follow, before confirming; and before the next task):
  - Very slow: 22–30 seconds
  - Slow: 15–22 seconds
  - **Normal: 10–15 seconds (recommended)**
  - Fast: 8–10 seconds
  - Very fast: 6–8 seconds
  Slower is gentler on your Instagram account. New or weak accounts
  should use Slow or Very slow.
- **Action limit / cycle** (default **50**, range 1–100) — how many
  successful follows before the worker takes an automatic rest.
- **Automatic rest, minutes** (default **60**, range 1–240) — how long
  that rest lasts. Afterwards the worker continues by itself (or waits
  for you, if restart-after-rest is off and the rest was a cooldown).
- **Auto-refresh task list** — when on, the available-task count on the
  Worker page refreshes every 30 seconds. It does not affect the
  worker itself, which always loads fresh tasks.
- **If it fails?** — what happens when the worker fails repeatedly:
  **Stop** leaves it off; **Start again** retries automatically.
- **Maximum retries** (1–10, default 3) — how many automatic restarts
  are allowed when "Start again" is chosen.

Recommended starting point: Normal speed, limit 50, rest 60 minutes,
auto-refresh on, If it fails = Stop. Lower the limit and slow down if
Instagram ever warns your account.

## 10. Status and log messages

The log uses plain words. The most common messages:

- **Task taken / Followed / Confirming / Task done** — the normal cycle.
  "Session reward" is what you earned since pressing Start.
- **Already followed** — you already followed that account; the task is
  still confirmed and paid.
- **No follow tasks right now** — PR.Social has no tasks for you at the
  moment. The worker waits and checks again by itself.
- **PR.Social is pausing tasks (paused)** — PR.Social temporarily paused
  Instagram tasks. Not an account error; the worker waits and retries.
- **Follows are being checked** — PR.Social is checking your follow
  list. The worker waits 5 minutes and continues automatically. Do not
  unfollow accounts during this time.
- **Hourly/daily limit reached** — PR.Social's own limit for your
  account. The worker rests about the stated minutes, then continues.
- **Asked us to slow down (rate limit)** — Instagram or PR.Social wants
  a slower pace. The worker rests and continues; consider a slower
  delay speed.
- **Action limit reached / Resting / Rest finished** — your own cycle
  limit and automatic rest (section 9) working as configured.
- **Could not follow / skipping this task** — that one task failed
  (private, deleted, or blocked account). It is cancelled and the
  worker moves on; your balance is not harmed.
- **Task needs a screenshot** — screenshot tasks are not done by
  Auto-Pilot; the task is cancelled and skipped.
- **Session was rejected / cookies expired** — cookies stopped working.
  Export fresh cookies and paste them on `/cookies`, then start again.
- **Temporarily limited follow actions (soft block)** — Instagram
  limited your account. Rest it for a few hours, then use a slower
  speed and a lower action limit.
- **Under review** (Worker/Wallet) — rewards PR.Social is still
  checking before they become withdrawable balance. This is normal.

## 11. Wallet and withdrawals

1. Open **Wallet** and let it sync with PR.Social.
2. Check the **balance** and the **methods** table: each method (for
   example USDT BEP-20, USDT TRC-20, TRX, TON, BTC, ETH, SOL — whatever
   PR.Social offers your account) has its own minimum and fee.
3. In the withdrawal form, enter the **amount** (or "withdraw all"),
   choose the **method/network**, and check the **destination address**.
   It is prefilled from your saved PR.Social address when available.
4. **Double-check the address and network.** Crypto sent to a wrong
   address or wrong network cannot be recovered by anyone.
5. Confirm. The request goes directly to PR.Social; this program never
   touches your money.
6. PR.Social may **hold** new withdrawals for a while (security hold,
   email confirmation) before paying. The status and history on the
   Wallet page show what PR.Social reports.

Only withdraw to an address you control, on the exact network named by
the method. If the balance is below a method's minimum, keep working
tasks or pick a method with a lower minimum.

## 12. Switching accounts, removing cookies, signing out

- **Switch PR.Social account:** open `/cookies`, paste the other
  account's PR.Social cookies, and save. The worker stops first; then
  sign-in, balance, wallet, and tasks all belong to the new account.
  Instagram cookies stay as they are — replace them too if the new
  PR.Social account has a different Instagram linked.
- **Replace Instagram cookies:** paste new ones on `/cookies` and save.
  Do this whenever the log says the Instagram session was rejected.
- **Remove Instagram cookies:** use the remove button on `/cookies`.
  The popup/banner return and the worker cannot start until new
  cookies are added.
- **Sign out:** use **Sign out** at the top. This removes the saved
  PR.Social cookies from this computer and stops the worker. Your
  PR.Social account itself is untouched; sign in again any time by
  pasting cookies.

## 13. Language

The interface, guide, and log follow your **browser language**
automatically on first visit. Pick another language manually at the top
of any page; the choice is remembered on this computer. Available:
English, Bahasa Indonesia, Русский, Español, Português, Türkçe,
العربية (right-to-left), हिन्दी, اردو (right-to-left), বাংলা,
Tiếng Việt, ไทย. This guide is translated in the `readme/` folder.

## 14. Backup and moving to another device

Everything personal is in **`data/config.json`** (cookies, settings,
language, last withdrawal method/address).

- **Backup:** copy the `data/` folder somewhere safe and private. It
  contains live cookies — treat the copy like a password.
- **Move:** install the program on the new device, start it once, stop
  it, replace its `data/config.json` with your copy, start again. You
  are signed in with the same accounts and settings.
- Do not run the same cookies on two machines at the same time; tasks
  can collide and PR.Social/Instagram may limit the account.

## 15. Updating to a new version

1. Stop the worker and close the program (Ctrl+C / close the window /
   `docker compose down`).
2. Unzip the new version **over** the old folder, replacing files, but
   **keep your `data/` folder** untouched.
3. Start again. Cookies, settings, and language are still there.

If something looks wrong after updating, hard-refresh the browser page
(Ctrl+F5) so it loads the new interface files.

## 16. Stopping and uninstalling

- **Stop the worker:** Stop button on `/worker`.
- **Stop the program:** Ctrl+C in its terminal, close the black window
  on Windows, or `docker compose down` for Docker.
- **Uninstall:** delete the program folder. Deleting `data/` inside it
  also deletes your saved cookies from this computer. Nothing else was
  installed anywhere (no registry entries, no background services),
  apart from Node.js/Docker themselves, which you may keep.

## 17. Safety and privacy

- Cookies are stored only in `data/config.json` on your machine
  (file mode 600 where supported) and sent only to **pr.social** and
  **instagram.com**. No seller server, no telemetry, no analytics.
- The program binds to **127.0.0.1** by default: only your own computer
  can open it. `HOST=0.0.0.0` exposes it to other devices — anyone who
  can open the page can use your cookies and withdraw your balance.
  Protect it (firewall, HTTPS reverse proxy with login, SSH tunnel).
- Never share cookies, screenshots showing cookies, or `data/config.json`
  with anyone, including people claiming to be support. Real support
  never needs your cookies.
- Automation always carries some account risk. Use moderate delays and
  rests, do not run 24/7 at very fast speed, keep your Instagram
  profile complete (photo, posts), and stop for a few hours if
  Instagram warns or limits the account.
- Earnings depend on PR.Social task supply and rules; no amount is
  guaranteed by this program.

## 18. Troubleshooting

- **"Node.js is not installed" / `node: command not found`** — install
  Node.js 18+ from https://nodejs.org, then open a **new** terminal and
  try again. Check with `node --version`.
- **Node version too old (below 18)** — update Node.js; old versions
  lack the built-in `fetch` this program uses.
- **Port 3000 already in use (EADDRINUSE)** — another copy is probably
  still running; close it, or start on another port:
  `PORT=3001 node server.js`, then open http://127.0.0.1:3001.
- **Page does not open** — is the program window/terminal still open?
  Did you use `http://127.0.0.1:3000` (not https)? On a server, check
  `HOST`/`PORT` and the firewall.
- **Sign-in rejects PR.Social cookies** — export again while signed in
  on pr.social; make sure the paste contains `token`; do not paste
  Instagram cookies into the PR.Social box. Sign out/in on pr.social
  and export fresh cookies if it still fails.
- **Instagram cookies rejected when saving** — the paste must contain
  `sessionid`, `csrftoken`, and `ds_user_id`. Export from
  instagram.com in a browser where that account is signed in.
- **Popup/banner "Connect Instagram first" keeps showing** — Instagram
  cookies are not saved yet. Add them on `/cookies`; the banner
  disappears once they are installed.
- **Worker will not start** — Auto must be on, Instagram cookies must be
  installed, and an Instagram account must be linked on PR.Social
  (check `/account`). Read the first log lines; they say what is missing.
- **No tasks for a long time** — task supply is PR.Social's decision;
  paused/limited states are handled automatically. Check pr.social
  directly to see if tasks exist for your account.
- **Tasks fail or Instagram limits the account** — rest a few hours,
  switch to Slow/Very slow, lower the action limit, and make sure the
  Instagram cookies belong to the account linked on PR.Social.
- **Balance looks old** — open `/wallet` to sync, or wait for the next
  task confirmation; under-review rewards are not balance yet.
- **Termux worker stops when the screen is off** — run
  `termux-wake-lock`, disable battery optimization for Termux, and keep
  Termux open. Some phones also need "allow background activity".
- **Docker page does not open** — `docker compose ps` to see if it runs,
  `docker compose logs` for errors; the address is
  http://127.0.0.1:3000 on the Docker host.
- **Forgot which account is signed in** — open `/account`; it shows the
  PR.Social username and linked Instagram.

## 19. FAQ

- **Does it work without my computer being on?** No. It runs where you
  start it: your computer, phone (Termux), Docker, or your server.
- **Can I close the browser tab?** Yes. The worker runs in the program,
  not in the tab. Keep the program itself running.
- **Can I use several PR.Social accounts?** One at a time per copy.
  Switch accounts on `/cookies`, or run separate copies in separate
  folders with different `PORT` values (and different Instagram
  accounts). Never run the same cookies twice at once.
- **Does it do likes, comments, or other networks?** No — Instagram
  follow tasks only. Screenshot tasks are skipped automatically.
- **Is my password needed?** Never. Only cookies, stored locally.
- **Why did rewards go to "under review"?** PR.Social checks some tasks
  before paying. They move to balance when PR.Social approves them.
- **Can I change the port or open it from my phone on the same Wi-Fi?**
  `PORT=8080 node server.js` changes the port. `HOST=0.0.0.0` opens it
  to your network — read the warning in section 17 first.
- **What does Reset do?** It only zeroes the current cycle counter; it
  does not delete cookies, settings, or earnings.

## 20. License

Provided for the buyer's own use. Do not redistribute.
