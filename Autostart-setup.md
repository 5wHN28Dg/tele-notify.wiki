These instructions are for Linux with systemd (Ubuntu and most others). The service runs as your user, so no sudo is needed. It is for the Nim bot; see [[Running the Nim bot]] first.

1. Log in once, before starting the service: `./telenotify login --config:config.json`
2. Install the service that comes with the repo:

```bash
mkdir -p ~/.config/systemd/user
cp deploy/tele-notify.service ~/.config/systemd/user/
# if the repo isn't in ~/tele-notify, edit WorkingDirectory and ExecStart in the copy
systemctl --user daemon-reload
systemctl --user enable --now tele-notify
loginctl enable-linger "$USER"     # keep it running when you're logged out
```

Logs: `journalctl --user -u tele-notify -f`

The service restarts the bot if it stops (`Restart=always`, after 30 seconds), and caps its memory at 2 GB. If you log the bot out from your phone, it stops with a message in the log telling you to run `telenotify login` again.

You can run `telenotify review` and `telenotify stats` while the service is running. `telenotify login` needs it stopped: `systemctl --user stop tele-notify`.
