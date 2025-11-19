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
Well it is because I couldn't find a way to get/install tesseract system-level binary on iOS.