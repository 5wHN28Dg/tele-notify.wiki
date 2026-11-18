Welcome to the tele-notify wiki!

Here you will find answers to FAQs, instructions on how to run the script on Android and maybe other things.

## The Nim bot (v4)

tele-notify was rewritten in Nim and replaced the Python bot on 2026-11-18 ([release v4.0](https://github.com/5wHN28Dg/tele-notify/releases/tag/v4.0)). The Python version (v3) is retired in [`legacy/`](https://github.com/5wHN28Dg/tele-notify/tree/main/legacy).

| Stage | What | Status |
|---|---|---|
| 1 | Filter core: `telenotify check` / `telenotify eval` | ✅ on `main` |
| 2 | OCR and job-board reading | ✅ on `main` |
| 3 | Telegram listener (TDLib), review queue, stats, downtime alerts | ✅ on `main` |
| 4 | Albums, edits, `telenotify compare`; a week of dry run beside the Python bot, then switch | ✅ switched 2026-11-18 |
| 5 | The terminal screen (`tui/`) | ✅ on `main` |

* [[New filter (v4)]]: how the new filter decides, and how to test your keywords.
* [[Running the Nim bot]]: build, log in, run, review, stats.
* [[Terminal screen]]: the dashboard, review queue, search and settings.
* In the repo: [`docs/rewrite-guide.md`](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/rewrite-guide.md) (how the code works) and [`docs/problems-report.md`](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/problems-report.md) (why the rewrite).

## Pages

* [[FAQ]]
* [[Job Boards]]
* [[Android Instructions]]
* [[Autostart setup]]
- [[Terminal screen|Terminal-screen]]: dashboard, review queue, search and settings in one screen
