# AutoFollow Studio Local

Your own PR.Social follow worker, on your own computer.

[English](en.md) · [Bahasa Indonesia](id.md) · [Русский](ru.md) · [Español](es.md) · [Português](pt.md) · [Türkçe](tr.md) · [العربية](ar.md) · [हिन्दी](hi.md) · [اردو](ur.md) · [বাংলা](bn.md) · [Tiếng Việt](vi.md) · [ไทย](th.md)

## What is this program?

AutoFollow Studio Local runs on your own computer or server. It takes Instagram follow tasks from PR.Social, follows the account with your cookies, confirms the task and collects the reward. Nothing is sent to the seller: your cookies stay on your machine and only talk to pr.social and instagram.com.

## Install and start

You need Node.js 18 or newer. Unzip the program, open a terminal in its folder and run: node server.js — then open http://127.0.0.1:3000 in your browser. Windows users can double-click start-windows.bat. Docker and Android (Termux) instructions are in the readme folder.

### Requirements

Node.js 18 or newer. No npm install, no database.

Windows: `start-windows.bat`

macOS / Linux:

```sh
./start.sh
```

```sh
node server.js
# http://127.0.0.1:3000
```

### Docker

With Docker you do not need Node.js on the host:

```sh
docker compose up -d
# http://127.0.0.1:3000
```

### Android (Termux)

Install Termux, then:

```sh
pkg update && pkg install nodejs unzip
unzip autofollow-studio-local.zip
cd autofollow-studio-local
termux-wake-lock
node server.js
# http://127.0.0.1:3000
```

Keep Termux open while the worker runs. Run termux-wake-lock first so Android does not freeze it.

## Get your cookies

Sign in on pr.social and instagram.com in your browser. Install a cookie-export extension (for example Cookie-Editor), open the site, export the cookies as JSON and paste them here. You can also paste the raw Cookie header text. PR.Social cookies need “token”; Instagram needs sessionid, ds_user_id and csrftoken.

## Sign in

Paste your PR.Social cookies on the sign-in page. The program checks them only with PR.Social and stores them locally in data/config.json. To switch PR.Social accounts later, replace the cookies on the Cookies page.

## Run the worker

Add your Instagram cookies, switch on Auto, then press Start Auto-Pilot. The worker takes one task at a time, follows, waits a random delay, confirms with PR.Social and moves to the next task. Stop it any time with Stop worker.

## Settings in plain words

Delay speed is the pause between actions — Normal is recommended. Action limit / cycle is how many successful follows each platform does before resting. Automatic rest is how long that rest lasts; afterwards the worker continues by itself. “Start again after the rest ends” does the same per platform. If it fails: Stop leaves the worker off; Start again retries up to the number you choose.

## Wallet and withdrawals

The Wallet page shows your PR.Social balance, withdrawal methods with minimums, saved addresses and history. To withdraw, enter the amount, pick a method, check the address twice and confirm. PR.Social may hold new withdrawals for a while before paying out.

## Stay safe

Cookies are like your password: never share them, and never paste them into websites you do not trust. This program binds to 127.0.0.1 by default, so only your computer can open it. If you run it on your own server with HOST=0.0.0.0, protect it with a firewall or reverse proxy — anyone who can open the page can use your cookies. Use moderate delays and rests to protect your Instagram account.

## Common problems

“Cookies expired”: sign in again on the site and paste fresh cookies. “No tasks”: PR.Social sometimes pauses tasks or limits them per hour — the worker waits and retries by itself. “Instagram limited”: rest the account for a few hours and use a slower delay. “Follows are being checked”: PR.Social is checking your follow list; the worker waits 5 minutes and continues automatically.

## Language

The interface follows your browser language automatically. You can also pick a language manually at the top of the page; your choice is remembered on this computer.

## Update

Download the new version, unzip it over the old folder and keep your data/ folder — your cookies and settings stay.
