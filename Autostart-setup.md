These instructions are for Linux with systemd (Ubuntu and most others). The service runs as your user, so no sudo is needed. It is for the Nim bot; see [[Running the Nim bot]] first.

1. Install the bot with `deploy/install.sh` (see [[Running the Nim bot]]); it also puts the service file in place.
2. Log in once, then start the service:

```bash
telenotify login
systemctl --user enable --now tele-notify
loginctl enable-linger "$USER"     # keep it running when you're logged out
```

Logs: `journalctl --user -u tele-notify -f`

The service restarts the bot if it stops (`Restart=always`, after 30 seconds), and caps its memory at 2 GB. If Telegram logs the account out (from your phone, or Telegram ends the session), the bot can't message you any more: it keeps one alert with the steps, and the terminal screen's Dashboard opens with "Not logged in to Telegram. Stop, run telenotify login, then Start." (`systemctl --user stop tele-notify`, `telenotify login`, `systemctl --user start tele-notify`). The same shows if the service starts before you've ever logged in.

You can run `telenotify review` and `telenotify stats` while the service is running. `telenotify login` needs it stopped: `systemctl --user stop tele-notify`.
