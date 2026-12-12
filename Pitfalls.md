# Pitfalls — clipcabinet

Append-only log of mistakes to avoid with this skill. The skill (SKILL.md) says what to DO;
this file says what NOT to do. **Never delete entries, even after a problem seems fixed.**

Entry format — **Trigger** (the situation) / **Wrong** (what was done) / **Correct** (what to do
instead) / **Reason** (optional).

## Don't trust the clip caption to identify or read a dense-UI screenshot
- **Trigger:** Reading a ClipCabinet screenshot to see what's on the user's screen, especially a dense UI (form, list, dropdown, long/tall page).
- **Wrong:** Using a caption as a transcription of a dense screen. It can misidentify the page and omit the exact row text.
- **Correct:** Treat the caption as a hint only. Get the recording id (the `/s/<shareToken>` is NOT the recording id — fetch `/s/<token>.md` or use `list_recordings` to get it), call `get_recording` for the signed `imageUrl`, download the PNG, and VIEW the pixels. For tall/large screenshots, slice into vertical strips (e.g. PIL) and run vision per strip so text is legible. Also check the captured `sourceUrl` — it identifies the page reliably.
- **Reason:** ClipCabinet captions are a single downscaled vision summary with no OCR; for dense UIs they mislead.

## Reading only the transcript/captions misses comment-only bugs
- **Trigger:** Summarizing a clip or listing its bugs when it has pinned comments.
- **Wrong:** Deriving issues solely from a transcript. For example, a row validation error may appear only in a pinned frame.
- **Correct:** Per SKILL.md's "Comments are the highest-priority signal" — read every comment and its pinned frame image before finalizing any bug/issue list. Cross-check anything the transcript says against the frame pixels before asserting it as fact.
- **Reason:** Reviewers can flag a specific point, an entire screenshot or an entire video. Read each comment in its own scope.
