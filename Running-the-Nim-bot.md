The Nim bot (v4) is the one that runs; it replaced the Python bot on 2026-11-18. `--dry-run` is still there for trying changes without forwarding anything.

## 1. Build

You need [Nim](https://nim-lang.org/install.html) 2.2, tesseract with Arabic, and, for TDLib (Telegram's official library), cmake, a C++ compiler and the zlib and OpenSSL headers.

```bash
JOBS=2 deploy/build-tdlib.sh      # once; about 4 GB of RAM per job, 20-60 minutes
mkdir -p ~/.config/tele-notify && cp config.json ~/.config/tele-notify/ && chmod 600 ~/.config/tele-notify/config.json
deploy/install.sh                 # build and install; run it again after each git pull
```

`build-tdlib.sh` builds the TDLib version the bot was tested with. `install.sh` puts `telenotify` and `telenotify-tui` in `~/.local/bin`, TDLib in `~/.local/lib/tele-notify/` and the systemd service in place (no sudo). Your settings live in `~/.config/tele-notify/config.json`; the state and the Telegram login in `~/.local/share/tele-notify/`. Every command finds the config by itself; `--config:FILE` picks another.

**On a server.** To run the bot on a server instead, give it a user of its own with lingering on (`loginctl enable-linger`), the same layout and service, and update it from your checkout with `deploy/push-to-server.sh USER@HOST [ssh options]`. It builds here, checks the new bot runs there, swaps the bot, TDLib, screen and service together, keeps the previous set for a rollback, and restarts the service, rolling back by itself if the bot doesn't stay up. The server needs python3 with venv, flock and GNU coreutils, and a glibc, libssl and libsqlite3 at least as new as the ones the bot was built against. Open the screen there with `ssh -t USER@HOST telenotify-tui`.

**Updates by themselves.** Each install also turns on a nightly self-update (a systemd user timer, around 04:00 Baghdad time). It installs the latest [GitHub release](https://github.com/5wHN28Dg/tele-notify/releases) when it's newer than what's installed, after checking the package's checksum, with the same checks and automatic rollback as a push. TDLib is kept as it is. If an update fails, you get an alert on the terminal screen and through your notification bot. See what it did with `journalctl --user -u tele-notify-update`; turn it off with `systemctl --user disable --now tele-notify-update.timer` (later installs leave it off).

## 2. Log in once

```bash
telenotify login
```

It asks for your phone number, the code Telegram sends you, and your two-step verification password if you have one. Then it lists your chats with their IDs, including archived ones (use these for `chats` and `target_chat`). The login is kept in `~/.local/share/tele-notify/tdlib` (change it with `data_dir`); that folder is only readable by you. Treat it like a password.

If Telegram asks for something the bot can't handle (an e-mail address, for example), it says so: log in once with an official Telegram app, then try again.

## 3. Run

```bash
telenotify run             # the real thing
telenotify run --dry-run   # judge and record, forward nothing, mark nothing read
```

It first goes through each chat's unread messages, oldest first, then watches for new ones. Every message is recorded, so nothing is judged or forwarded twice, even across restarts. To run it on boot, see [[Autostart setup]].

## 4. Review the unclear posts

```bash
telenotify review
```

For each post: `s` approves it, `d` discards it, `n` skips, `q` quits. `s` and `d` ask first ("Send this post to the channel? [y/N]"); only `y` goes ahead. In a script (input isn't a terminal) it does nothing unless you add `--yes` or `--no` to answer every question. `review` only records your choice, so it works while the bot runs. The bot sends what you approved after a 30-second undo window (`"undo_seconds"` in config.json: 0 turns it off, at most 600), during which the terminal screen can undo it. Posts that failed (a flood limit, an unreadable picture) also end up here, with the reason.

## 5. See what each channel brings

```bash
telenotify stats --days:30
```

Per channel: how many posts were published, sent to review and rejected, and how many were forwarded.

Dry runs keep their own records: add `--dry-run` to `review` and `stats` to look at them.

`telenotify stats` also shows the forwarding time: how long a post takes from going up in its chat to reaching your channel. It shows three lines: live posts, posts caught up after downtime, and posts sent after your review. Each says the typical time and the time 95 of 100 posts stay within. Posts from before v4.3.0 have no date and are left out. When it starts the first time after updating, the bot upgrades its state file and keeps a copy of the old one beside it (`state.sqlite3.bak-0`).

## Compare with the Python bot (stage 4, done)

While the dry run runs, it notes what the Python bot sends to your channel. Then:

```bash
telenotify compare --days:7
```

lists what both bots published, what only Python published (with the Nim bot's verdict and reasons), and what only the Nim bot would have published.

## Albums and edits

The pictures of an album are judged as one post and forwarded together. A post that was rejected and later edited into a job ad is judged again; published or reviewed posts are never forwarded twice because of an edit.

## When a chat doesn't allow forwarding

By default (`"forward_fallback": "link"`) the bot posts two lines instead: `match: <role>` and `post link: <link>`. A private chat's link only opens for its members. With `"forward_fallback": "summary"` (on in production since 2026-11-22), a post from a **public channel** gets the bot's own short summary (role, place and where it came from, in Arabic, at most 400 characters), and a post from anywhere else goes to the review queue, with nothing posted. Numbers in the summary that Telegram could read as a card number are broken up with "·". If a summary or link can't be sent, the post goes back to the review queue with the reason, and repeated failures are counted ("could not send (3 tries): …"). Any other value stops the bot at start-up with a config error.

## Alerts

If the bot was not running, or had no connection, for more than 10 minutes, it tells you in Saved Messages when it's back. It also tells you when Telegram refuses a forward (for example, you can no longer post in your channel). Set `"alerts": false` to only log these, and `alert_after_minutes` to change the 10 minutes.

## Startup backlog

At startup the bot reads every watched chat's unread messages first and logs its progress (`backlog: 25/187 checked`). If a chat can't be read (no connection yet, a timeout), it's tried again about every minute, then less often, until it works; nothing in that chat is marked read before then, so its backlog isn't lost.

## Chats you can't read any more

If a watched channel or group bans you, removes you, or can't be read any more (for example it went private), the bot tells you once in Saved Messages, e.g. "you were banned from X: tele-notify can't read it any more". A public channel you never joined is fine: the bot reads it anyway. Alerts from a dry run say "[dry run]".

## Terminal screen

To watch and manage the bot from a terminal (dashboard, review queue, search, settings), see [[Terminal screen|Terminal-screen]].


**Instagram posts linked in ads (optional).** Instagram shows its posts only to logged-in visitors, so the bot reads them through a kittygram (an open-source Instagram front end, codeberg.org/irelephant/kittygram) on the same server: set `"instagram_frontend": "http://127.0.0.1:8430"` in config.json (kittygram's `allow_json` must be on). The bot then reads up to two linked posts per ad, up to three pictures each, with OCR, within about 45 seconds; a short ad whose Instagram post can't be read goes to review instead of being rejected. Share links (`instagram.com/share/…`) aren't read.

To install kittygram on a Debian or Ubuntu server, run `sudo sh deploy/install-kittygram.sh` from a checkout. It takes a few minutes the first time: it installs a few packages, adds a `kittygram` user, builds what kittygram needs in `/opt/kittygram` from checked downloads, and starts it as a service that only this machine can reach (port 8430; give another port as the first argument). At the end it prints the `instagram_frontend` line to put in config.json. Run it again any time: it keeps kittygram's settings and only rebuilds what changed.

**Notifications on your phone and laptop (optional).** Messages the bot writes to your Saved Messages never notify you, because they come from yourself. To get real notifications, make a bot of your own: open @BotFather in Telegram, send `/newbot`, press **Start** in the new bot's chat, and put its token in config.json as `"notify_bot_token": "…"`. tele-notify then tells you through that bot:
- when a post goes to the review queue ("🔎 For review"),
- when one is published ("✅ Published"),
- and every alert.

A backlog after downtime sends one summary ("📥 Backlog read: …") instead of one message per post. The first time it reaches you it says "🔔 tele-notify notifications are on". You can turn kinds off with `"notify_published": false` and `"notify_review": false`, or with their switches in the terminal screen's Settings → Bot (which also says when nothing can be sent: no or a malformed token, or a dry run); `"alerts": false` turns the alerts off. If the bot can't reach you (Start not pressed, or a wrong token), the terminal screen shows an alert. Keep the token secret.

**Managing tele-notify from your notification bot (since v4.8.0).** With `notify_bot_token` set, you can also run it from that bot's chat:
- Each post for review comes with **Send**, **Match, don't send** and **Discard** buttons. They record your decision exactly as `telenotify review` and the terminal screen do. Send waits for the undo window (`undo_seconds`, 30 s by default). An **Undo** button stays on the message as long as the screen could undo it: until the bot starts sending the post, and for a match or a discard, any time.
- The message keeps itself up to date: it shows "being sent", then "Sent to your channel.". If a send fails, it says why and gives you the buttons back. If the bot was stopped while sending, it warns that the post may already be in your channel.
- `/status` shows whether the bot is running and connected, dry run or real, its version, what's waiting for review and the last alert. `/stats` shows today's numbers and the last 7 days'. `/help` lists the commands.
- Only your own Telegram account can use any of this: the bot ignores everyone else without answering.
- `"bot_control": false` turns the buttons and commands off; the notifications stay. They are on for the real bot by default and off for a dry run, because Telegram lets only one program read a bot's chat.
- To keep the buttons current across restarts, the bot keeps each review message's chat and message id for an hour after your decision. It keeps them until a send in progress finishes, but never more than 24 hours, and deletes them at once if the message is gone.
