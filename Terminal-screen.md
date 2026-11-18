A live screen for the Nim bot, built with [Textual](https://github.com/Textualize/textual). Open it from a terminal whenever you want and close it again; the bot keeps running either way. Keyboard and mouse both work.

```bash
cd ~/tele-notify/tui
.venv/bin/telenotify-tui --config:/path/to/config.json            # the real bot
.venv/bin/telenotify-tui --config:/path/to/config.json --dry-run  # the dry run
```

First time: `python3 -m venv .venv && .venv/bin/pip install -e .` in that folder.

| Tab | Key | What it does |
|---|---|---|
| Dashboard | `1` | Running? connected? dry run or real; start / stop / restart (asks first); posts judged today and this week; 14-day chart; numbers per channel; live feed with reasons; alerts; channels that blocked you, became unreadable or went silent |
| Review | `2` | The review queue. Read each unsure post, then `s` send or `d` discard; `u` undoes the last choice if the bot hasn't sent it yet; `o` opens the link; `r` shows what the filter read from its links. Every choice is also saved as a test label |
| Search | `3` | Search everything the bot judged and see why; `j` re-judges a post with your current settings (`J` follows links too); `p` lets you paste any post to try it |
| Settings | `4` | Keywords, places, watched chats (by name), the target chat and the bot's options; `t` tests your change on the corpus first; `ctrl+s` saves with a backup and offers to restart the bot |

`ctrl+r` refreshes the tab; `ctrl+q` quits (it asks first if Settings has unsaved changes).

How it works: the bot does all the work and keeps its state in `state.sqlite3`; the screen reads that, writes your review choices the same way `telenotify review` does, edits `config.json`, and runs the `telenotify` program whenever the filter itself is needed, so the screen and the bot never disagree about a verdict.

Settings it adds to `config.json`: `keep_text_days` (default 90) is how long each post's text is kept for searching.
