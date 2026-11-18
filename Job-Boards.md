Besides the Telegram channels themselves, tele-notify reads the **job page** when a post links to a known job board. Many posts are only "#Basrah + a link", and the details (experience, location) live on the page.

## Supported (v4, Nim)

The list was chosen by counting the links in the 3,834 latest posts of the watched channels (November 2026).

| Board | Example link | What is read |
|---|---|---|
| [Khana](https://khana.jobs/) | `khana.jobs/jobs/9915` | title, location, description (from Khana's API) |
| [Taeen](https://taeen.iq/ar) | `taeen.iq/ar/jobs/<id>` | title, city, years of experience, description (from Taeen's API) |
| [LinkedIn](https://www.linkedin.com/) jobs | `linkedin.com/jobs/view/<id>` | title (includes the location) and description |
| LinkedIn posts | `linkedin.com/posts/...` | the post text |
| `lnkd.in` short links | `lnkd.in/<code>` | followed to the real page, which is read if supported |
| [Yadanoo](https://yadanoo.com/) (formerly Iraq Jobs Scout) | `yadanoo.com/job/<id>` | the page's structured job data (schema.org JobPosting) |
| [Shift](https://shift-iraq.com/) | `shift-iraq.com/jobs/<id>` | same |
| [Workable](https://jobs.workable.com/) job board | `jobs.workable.com/view/<id>/...` | title, location, description and requirements (structured job data; "remote" is ignored there because Workable sets it for hybrid jobs too) |
| Workable company pages | `apply.workable.com/<company>/j/<code>`, `<company>.workable.com/j/<code>` | title, every listed location (+ "remote" only for remote jobs in Iraq), description, requirements, benefits (from Workable's public API) |
| [mselect](https://www.mselect.com/) | `mselect.com/job/<slug>-<id>` | the page's structured job data; accented place names ("Muḩāfaz̧at Maysān") are read as "Maysan" |

Any other career site that publishes schema.org `JobPosting` data can be added without code: put its domain in `extra_job_sites` in `config.json`.

Rules:
- Only posts with **exactly one** job link are followed; a post with several links is usually several jobs. (A Workable job-board link plus a company-page link count as one: the company page is read.)
- Each download has a 20-second limit, and a failure never stops the bot.

## No longer supported

* **Iraq Jobs Scout**: `iqjscout.com` now redirects to Yadanoo's home page, so old links lead nowhere.

The retired Python version (v3, in `legacy/`) read the old list: IJS, LinkedIn, Taeen, Khana, Workable, mselect.
