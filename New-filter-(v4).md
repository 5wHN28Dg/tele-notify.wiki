The v4 filter is written in Nim. For every post it gives one of three verdicts, **with the reasons**:

| Verdict | Meaning |
|---|---|
| `publish` | Positive evidence that it's an entry-level job in your field, in Basra (or remote) |
| `review` | Role and place fit, but the level is unclear. Waits in tele-notify's review queue (`telenotify review`) |
| `reject` | Not for you; the reason says why |

## What it reads

Before deciding, v4 gathers:
- the post text;
- the text in its pictures (OCR with tesseract, Arabic and English; it runs in the background, so the bot never freezes);
- the job page, when the post has exactly one link to a supported board. See [[Job Boards]].

## How it decides

1. **Not a job advert?** Job seekers (including CVs: a line that is just "WHO AM I?" or "Career objective"), course ads and school notices are rejected; so is a post with no job wording at all (مطلوب، تعلن، hiring, vacancy, CV…).
2. **Multi-job posts** are split into one block per job, so the experience requirement of job 2 doesn't spoil job 5. A numbered job counts as yours when it names your title, or when it names some job ("3. Commissioning Engineer") and asks for your degree; another job's lines and requirements stay with it.
3. For each job:
   * **Role**: your keywords, ignoring roles marked senior/lead/manager/مشرف/اول…
   * **Location**: a "📍 / Location: / موقع العمل / من سكنة" line decides first. "شارع البصرة" in Baghdad isn't Basra.
   * **Experience**: the *number* of years required is extracted ("3+ years", "خبرة لا تقل عن ٣ سنوات", "سنة – خمس سنوات" → 1). More than `max_experience_years` (default 1) means reject. Years marked optional ("preferred", "a plus", "يفضل") only send the post to review; but "preferably" / "يفضل" *after* the years and followed by a field ("5 years, preferably in banking", "خبرة 3 سنوات ويفضل في النفط") only makes the field optional, so the years count.
   * **Certifications**: a required cert means reject. "Apply even if you don't meet every requirement" can only excuse a cert, never years.
   * **Level**: an entry-level word (intern, حديث التخرج…), "0–1 years", or an entry-level role (help desk) means publish. Nothing either way means review.
   * **Held back for review** even with an entry-level word:
     - it asks for "extensive / proven / strong experience" or "خبرة واسعة" as a requirement;
     - it's only for current students ("ان يكون احد طلبة المرحلة الثالثة", "current students only") and doesn't mention graduates;
     - your role only matched as a degree ("Degree in Engineering") and the headline has a senior word ("HSE Lead"), unless the post welcomes fresh graduates or is a graduate programme.
3. **Last: a paid course is held for review** (since v4.6.0). A post that would be published, but looks like an advert for a course or training you pay for, goes to review instead. That means a fee or discount (خصم, رسوم, سعر) plus two more kinds of sign: registration (فتح باب التسجيل), course structure (محاور, مدة الدورة), a training centre or academy, or course words (دورة, برنامج تدريبي). It never rejects anything, so a real job caught by mistake is one key away in review. Any hiring or pay word keeps a post published as before: راتب, تعيين, مكافأة, منحة, مطلوب, التقديم, الشروط, looking for, and the like. So a course advert that uses one of those still gets through. A fee next to "مجاناً", "لا توجد اي رسوم" or "تتحملها الشركة", "الرسوم الهندسية" (drawings), and staff discounts don't count as fees.

Old behaviour: posts with nothing about level were *published*. On real data that caused most false positives. To get it back, set `"publish_when_unsure": true` in `config.json`.

## Testing your keywords

```bash
nimble build -d:release
./telenotify check --config:config.json post.txt     # one post, with reasons
./telenotify check --config:config.json --image:ad.jpg --show-text post.txt   # with a picture; show what it read
./telenotify eval --config:config.json corpus.jsonl  # a labelled collection of posts
```

`corpus.jsonl` has one JSON object per line: `{"id": 1, "text": "...", "label": "TRUE"}` (`TRUE`, `FALSE` or `UNSURE`). Add `--show:fp` to list the false positives.

## New optional config keys

`max_experience_years`, `publish_when_unsure`, `field_keywords_en/_ar`, `extra_seniority`, `extra_job_signals`, `extra_not_a_job`, `extra_other_places`, `extra_location_markers`, `extra_role_exclusions`. Your existing keys work unchanged; `responsibility_keywords` is no longer used.

The full explanation is in [`docs/rewrite-guide.md`](https://github.com/5wHN28Dg/tele-notify/blob/main/docs/rewrite-guide.md).
