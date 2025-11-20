### How do I get my Telegram API credentials?
READ the README
### What chat IDs should I use in config.json?
After running the script provided in the README you should end up with something like this `-1001725858368: شعبة التأهيل والتوظيف - الجامعة التقنية الجنوبية`, the chat ID is the entire number (including the negative sign if there is any) `-1001725858368`
### Which version should I use - v1 or v2?
READ the README
### Why isn't the script forwarding any messages?
Either the filter is too strict or logic is wrong, check your conditions and logic.
### How does the script determine if a job is “entry-level” vs “mid-level”?
Any term in the `entry_level` list is treated as entry-level, the same logic applies to the rest.
### Will this get my Telegram account banned?
I have been running the script intermediately for the past 3-ish months as the backend for my channel and still not even a single issue, so unless you abuse it, break TG ToS, or your use case is high volume then you should be safe.
### Can I use this for non-job-related filtering?
Yes, as long as you don't get scared by looking at source codes.
### Why do I get 'pytesseract.pytesseract.TesseractNotFoundError'?
You haven't installed tesseract system-level binary.
### How do I add a new filter criterion?
Use your brain.
### Why does the script sometimes forward messages to 'me' instead of target_chat?
This is something temporary that I have implemented after switching to the new filtering logic for jobs, to catch any false negative, I think I will remove it once I am fully confident with the robustness of experience, responsibility, certification logic.
### Why there is only Android instructions (where is iOS)?
Well, it is because I couldn't find a way to get/install tesseract system-level binary on iOS.
### Do I need to keep the script running 24/7?
It depends on whether you want to watch for new messages or not, if getting a message forwarded ASAP is that important to you, if not then nuke `new_message_handler` out and make some very tiny changes, and you will be able to maybe run this for free using GitHub actions (I haven't tried it myself, but that was one of my options early in the project development, before the introduction of `new_message_handler`).
### What does the duplicate detection threshold (0.8 similarity) mean?
It means if the message to be sent/forwarded is 80% or more similar to any of the last 10 forwarded messages then this message will be flagged as a duplicate, needless to say that a `1.0 similarity` means an exact character to character match; after months with 0.8 it seems spot on for my use case.
### Can I add support for other languages besides English and Arabic?
Yep you can, just adjust the regex patterns used as needed (easier said than done)
### Why are there two separate branches (main vs testing)?
I mean this should be obvious, the `main` branch is the stable version, “it just works”, the `testing` branch is where I test new ideas and features, so things can sometimes break but most of the time it will work (even better than `main`), whenever I feel confident enough in the `testing` branch I merge it with main (which happens every few months, no strict schedule though).
### Why store recent_messages in config.json instead of a database?
Because it gets the job done, I do not need a database for my use case, though there is a real (though almost negligible) benefit in storing it in a DB, so **maybe** this will change in the future.
### How can I test my keyword filters without actually forwarding messages?
I will provide the `test.py` file that I am using to test new changes to the filtering system.
### What's the best way to debug why a specific message wasn't matched?
read the previous question.
### How do I handle the 'special_chat' with web scraping?
you know what, I think I need to do something about this!
### Why use Telethon instead of python-telegram-bot or Pyrogram?
I blindly trusted Telethon devs when they said (I think) “we are the best” (not exactly, i did look into it a bit when i started working on this)