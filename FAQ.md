## Setup & Configuration

<details>
<summary><strong>How do I get my Telegram API credentials?</strong></summary>
READ the README
</details>

<details>
<summary><strong>What chat IDs should I use in config.json?</strong></summary>
After running the script provided in the README, you should end up with something like this -1001725858368: شعبة التأهيل والتوظيف - الجامعة التقنية الجنوبية, the chat ID is the entire number (including the negative sign if there is any) -1001725858368
</details>

<details>
<summary><strong>Which version should I use - v1 or v2?</strong></summary>
READ the README
</details>

<details>
<summary><strong>Why is there only Android instruction (where is iOS)?</strong></summary>
Well, it is because I couldn't find a way to get/install tesseract system-level binary on iOS.
</details>

## Troubleshooting & Common Errors

<details>
<summary><strong>Why isn't the script forwarding any messages?</strong></summary>
Either the filter is too strict or the logic is wrong. Check your conditions and logic.
</details>

<details>
<summary><strong>Why do I get 'pytesseract.pytesseract.TesseractNotFoundError'?</strong></summary>
You haven't installed the tesseract system-level binary.
</details>

## Filtering Logic & Script Behavior

<details>
<summary><strong>How does the script determine if a job is “entry-level” vs “mid-level”?</strong></summary>
Any term in the entry_level list is treated as entry-level, the same logic applies to the rest.<br><br>In v4 (Nim) the filter needs <i>positive</i> evidence of entry level (a level word, "0-1 years", or an entry-level role); see [[New filter (v4)]].
</details>

<details>
<summary><strong>Why does the script sometimes forward messages to 'me' instead of target_chat?</strong></summary>
This is something temporary that I have implemented after switching to the new filtering logic for jobs, to catch any false negative, I think I will remove it once I am fully confident with the robustness of experience, responsibility, certification logic.
</details>

<details>
<summary><strong>What does the duplicate detection threshold (0.8 similarity) mean?</strong></summary>
It means if the message to be sent/forwarded is 80% or more similar to any of the last 10 forwarded messages then this message will be flagged as a duplicate, needless to say that a 1.0 similarity means an exact character to character match; after months with 0.8 it seems spot on for my use case.
</details>

## Development, Customization & Testing

<details>
<summary><strong>Can I use this for non-job-related filtering?</strong></summary>
Yes, as long as you don't get scared by looking at source code.
</details>

<details>
<summary><strong>How do I add a new filter criterion?</strong></summary>
Use your brain.
</details>

<details>
<summary><strong>Can I add support for other languages besides English and Arabic?</strong></summary>
Yep you can, just adjust the regex patterns used as needed (easier said than done)
</details>

<details>
<summary><strong>How can I test my keyword filters without actually forwarding messages?</strong></summary>
With the v4 (Nim) filter: `./telenotify check --config:config.json post.txt` shows the verdict and the reasons, and `./telenotify eval` runs it over a whole labelled collection. See [[New filter (v4)]].
</details>

<details>
<summary><strong>What's the best way to debug why a specific message wasn't matched?</strong></summary>
Run `./telenotify check` on it: every verdict lists its reasons (which role, which location line, how many years of experience were found, and so on).
</details>

## Architecture & Design Choices

<details>
<summary><strong>Why are there two separate branches (main vs. testing)?</strong></summary>
I mean this should be obvious, the main branch is the stable version, “it just works”, the testing branch is where I test new ideas and features, so things can sometimes break but most of the time it will work (even better than main), whenever I feel confident enough in the testing branch I merge it with main (which happens every few months, no strict schedule though).
</details>

<details>
<summary><strong>Why store recent_messages in config.json instead of a database?</strong></summary>
Because it gets the job done, I do not need a database for my use case, though there is a real (though almost negligible) benefit in storing it in a DB, so **maybe** this will change in the future.
</details>

<details>
<summary><strong>Why use Telethon instead of python-telegram-bot or Pyrogram?</strong></summary>
I blindly trusted Telethon devs when they said (I think) “we are the best” (not exactly, I did look into it a bit when I started working on this).
</details>

## Usage & Safety

<details>
<summary><strong>Will this get my Telegram account banned?</strong></summary>
I have been running the script intermediately for the past 3-ish months as the backend for my channel and still not even a single issue, so unless you abuse it, break TG ToS, or your use case is high volume then you should be safe.
</details>

<details>
<summary><strong>Do I need to keep the script running 24/7?</strong></summary>
It depends on whether you want to watch for new messages or not, if getting a message forwarded ASAP is that important to you, if not then nuke new_message_handler out and make some very tiny changes, and you will be able to maybe run this for free using GitHub actions (I haven't tried it myself, but that was one of my options early in the project development, before the introduction of new_message_handler).
</details>