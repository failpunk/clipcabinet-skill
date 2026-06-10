# ClipCabinet MCP tools

Auth: a Bearer API token, minted by the user in Settings then API tokens.

- `list_recordings(kind?)` — the user's clips. Returns id, title, summary,
  durationSec, status, createdAt, and `kind` ("video" | "screenshot").
  durationSec is 0 for screenshots. Pass `kind` to filter.
- `search_recordings(query, kind?)` — semantic search over the title+summary
  embedding. Returns ranked clips with `kind`.
- `get_recording(id)` — full details. For `kind="video"`: metadata, transcript
  turns, sampled frames with captions, artifacts, and 1-hour signed URLs
  (videoUrl, audioUrl, frame PNGs). For `kind="screenshot"`: transcript is
  empty, frames has exactly one entry (the screenshot + a vision caption), and
  imageUrl plus optional contextImageUrl are populated. Capture context
  (viewport, screen, devicePixelRatio, userAgent, pageTitle, sourceUrl) is
  returned for both when set.
- `search_within_recording(id, query)` — semantic search across one clip's
  transcript turns and frame captions; returns top hits with timestamps and a
  `{recordingId}@{timestampMs}` cite.
- `get_frame(id, timestampMs)` — the frame PNG nearest the timestamp as a 1-hour
  signed URL plus its caption.
- `get_audio_clip(id, startMs, endMs)` — a 1-hour signed URL for the extracted
  audio segment. Screenshot clips have no audio; this returns
  `{ error: "audio_unavailable" }` instead of throwing.
- `list_artifacts(query?)` — cross-clip artifact search: every URL, error, code
  snippet, file path, or ticket id, each with surrounding context and a cite.

Signed URLs expire in one hour. Fetch them promptly.
