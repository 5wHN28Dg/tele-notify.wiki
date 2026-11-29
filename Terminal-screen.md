A live screen for the Nim bot, built with [Textual](https://github.com/Textualize/textual). Open it from a terminal whenever you want and close it again; the bot keeps running either way. Keyboard and mouse both work.

```bash
telenotify-tui             # the real bot
telenotify-tui --dry-run   # the dry run
```

It's installed with the bot by `deploy/install.sh` (see [[Running the Nim bot]]) and finds the config by itself (`~/.config/tele-notify/config.json`; `--config FILE` picks another).

**Arabic text** is shown right to left in reading order. The screen picks the right way for your terminal: in Kitty only the word order is changed (Kitty joins the letters itself), elsewhere it reorders and joins the letters and tells the terminal not to reorder again. If Arabic still looks reversed, choose by hand with `--bidi=full`, `--bidi=words` or `--bidi=off` (or `TELENOTIFY_BIDI=...`). Under tmux, pick the mode by hand. In GNOME Terminal or Ptyxis, use a monospace font that has Arabic letters, such as DejaVu Sans Mono: with one that doesn't (Ubuntu Sans Mono, for example) the letters come from a wider fallback font and overlap, so words run together and letters like ر and ا seem to vanish. Text you select and copy in the screen comes out as it was written.

| Tab | Key | What it does |
|---|---|---|
| Dashboard | `1` | Running? connected? dry run or real; start / stop / restart: `s` opens a Service menu (Start, Stop, Restart; arrows and Enter, or a click; Esc closes), and every action asks first (Cancel is the default, and a press in the first half second is ignored); posts judged, published, sent for review, rejected and forwarded over a period you pick (`p`: today, 7 or 30 days, this month, this year, all time, or your own dates with `d`), with a chart (█ publish, ▚ review, ▌ reject, in the theme's colours) and numbers per channel; live feed with reasons; alerts; channels that blocked you, became unreadable or went silent |
| Review | `2` | The review queue. Read each unsure post, then `s` send or `d` discard, or `k` ("match, don't send") for a match that already reached your channel another way; in the dry run, send only records your choice. An approved post waits 30 seconds before the bot sends it (`undo_seconds` in Settings → Bot: 0 turns it off, at most 600), counted down at the top ("sent to the channel in 23 s (u undoes)"); `u` undoes the last choice until the bot starts sending it. In History (`h`), `u` undoes the choice under the cursor if it isn't sent yet (a discard, a match, or an approval still waiting), including choices made with `telenotify review`. If the bot isn't running, or isn't logged in, the screen says when the post will be sent instead of counting down; `o` opens the link; `r` shows what the filter read from its links; `y` copies the post's text. Every choice is also saved as a test label |
| Search | `3` | Search everything the bot judged and see why; `j` re-judges a post with your current settings (`J` follows links too); `p` lets you paste any post to try it; `y` copies the open post's text |
| Settings | `4` | Keywords, places (pick an item, then `del`/`x` deletes, `enter` edits, `a` adds, or use the buttons; `D` removes duplicates), watched chats (by name), the target chat and the bot's options; `t` tests your change on the corpus first; `ctrl+s` saves with a backup and offers to restart the bot. The status bar counts unsaved changes, problems and warnings, and a section with a problem has " !" on its tab. Settings → Screen has the letter-keys switch |

In a window under 100 columns the Dashboard shows the Bot box and the Activity box one at a time, full width: `v` flips between them (and `p` / `d` show Activity first); under 30 rows the post details below the live feed take less room.

`ctrl+r` refreshes the tab; `ctrl+q` quits (it asks first if Settings has unsaved changes); `ctrl+p` opens the command palette, which also offers every letter-key action. Pressing the key of the tab you're already on moves you into it, and a tab's keys also work while the tab bar has the focus. Only the two checked themes, dark and light, are offered.

**Letter keys off.** If single-letter shortcuts get in your way, turn them off in Settings → Screen, or with ctrl+p → "Letter keys: turn off". The ctrl and number keys, arrows, Enter, Esc and the dialogs' y/n keep working, typing boxes take every letter, the header says "letter keys off (ctrl+p)", and the first letter you press says how to turn them back on. The choice is kept in `screen.json` beside `config.json` (the bot never reads it).

How it works: the bot does all the work and keeps its state in `state.sqlite3`; the screen reads that, writes your review choices the same way `telenotify review` does, edits `config.json`, and runs the `telenotify` program whenever the filter itself is needed, so the screen and the bot never disagree about a verdict.

If another program holds the state file locked for a moment (the bot writing, a backup), the Dashboard and Review say "The state file is busy (another program has it locked); retrying…" and carry on by themselves; a review choice that couldn't be saved stays on screen ("NOT recorded … try again") until you make the next one. Search and Settings use the same words: Search says "file busy" by its count with the full sentence beside the results (ctrl+r searches again); Settings says it in its Chats section and keeps working without the chat list. If the state file can't be read at all, every tab says "Can't read the state file. Check the bot's log: journalctl --user -u tele-notify" and keeps what it last showed.

Settings it adds to `config.json`: `keep_text_days` (default 90) is how long each post's text is kept for searching.

How the screen, the command line and the bot's messages are checked: the [UX profile](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/ux-profile.md) (under the owner's general UI and UX policy, adopted 2026-11-19) and the older [project policy](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/UI-UX-POLICY.md). Known gaps are the [`ux` issues](https://github.com/5wHN28Dg/tele-notify/issues?q=is%3Aopen+label%3Aux).
