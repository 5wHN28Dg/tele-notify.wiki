Welcome to the tele-notify wiki!

Here you will find answers to FAQs, instructions on how to run the script on Android and maybe other things.

## 🚧 The Nim rewrite (v4)

tele-notify is being rewritten in Nim, in stages. The Python version keeps working until the new one is proven side by side.

| Stage | What | Status |
|---|---|---|
| 1 | Filter core: `telenotify check` / `telenotify eval` | ✅ on `main` |
| 2 | OCR and job-board reading | ✅ on `main` |
| 3 | Telegram listener (TDLib), review queue, stats, downtime alerts | ✅ on `main` |
| 4 | Albums, edits, `telenotify compare`; a week of dry run beside the Python bot, then switch | 🔄 code on `main`, dry run running |

* [[New filter (v4)]]: how the new filter decides, and how to test your keywords.
* [[Running the Nim bot]]: build, log in, dry run, review, stats.
* In the repo: [`docs/rewrite-guide.md`](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/rewrite-guide.md) (how the code works) and [`docs/problems-report.md`](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/problems-report.md) (why the rewrite).

## Pages

* [[FAQ]]
* [[Job Boards]]
* [[Android Instructions]]
* [[Autostart setup]]
- [[Terminal screen|Terminal-screen]]: dashboard, review queue, search and settings in one screen
