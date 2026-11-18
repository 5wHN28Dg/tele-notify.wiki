These instructions are for Linux with systemd (Ubuntu and most others). The service runs as your user, so no sudo is needed. It is for the Nim bot; see [[Running the Nim bot]] first.

1. Install the bot with `deploy/install.sh` (see [[Running the Nim bot]]); it also puts the service file in place.
2. Log in once, then start the service:

```bash
telenotify login
systemctl --user enable --now tele-notify
loginctl enable-linger "$USER"     # keep it running when you're logged out
```

Logs: `journalctl --user -u tele-notify -f`

The service restarts the bot if it stops (`Restart=always`, after 30 seconds), and caps its memory at 2 GB. If you log the bot out from your phone, it stops with a message in the log telling you to run `telenotify login` again.

You can run `telenotify review` and `telenotify stats` while the service is running. `telenotify login` needs it stopped: `systemctl --user stop tele-notify`.
