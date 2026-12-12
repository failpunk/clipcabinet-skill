# ClipCabinet MCP tools

Auth: a Bearer API token, minted by the user in Settings then API tokens.

- `list_recordings(kind?, limit?, since?)` — the user's clips, newest first.
  Returns id, title, summary, durationSec, status, createdAt, and `kind`
  ("video" | "screenshot"). durationSec is 0 for screenshots. Pass `kind` to
  filter. **`limit` defaults to 20 and caps at 100; `since` (ISO-8601) is the
  only time filter — there is no "before"/offset.** So a single call cannot
  enumerate a library larger than 100. A full result may be incomplete. Filtering by kind can split the
  results, but a full batch within a kind may still omit older clips.
  Moving the lower bound forward cannot retrieve older records. Report the
  limitation and use search for a specific clip. Never mutate clips to page.
- `search_recordings(query, kind?, limit?)` — semantic search over the title+summary
  embedding. Returns ranked clips with `kind`.
- `get_recording(id)` — full details. For `kind="video"`: metadata, transcript
  turns, sampled frames with captions, artifacts, and 1-hour signed URLs
  (videoUrl, audioUrl, frame PNGs). For `kind="screenshot"`: transcript is
  empty, frames has exactly one entry (the screenshot + a vision caption), and
  imageUrl plus optional contextImageUrl are populated. Capture context
  (viewport, screen, devicePixelRatio, userAgent, pageTitle, sourceUrl) is
  returned for both when set. **`comments[]` — read these first** (see
  SKILL.md): each has `authorName`, `body`, the user-selected `type`
  (`general`, `bug`, `text_change`, or `feature`), `timestampMs`, and an `anchor`.
  `anchor.type="point"` includes normalized `xFrac`/`yFrac`;
  `scope="clip"` explicitly means the comment applies to the entire clip; `scope="point"` means a specific location/time.
  `anchor.type="clip"` targets the entire video, with no pin or timestamped frame. Its legacy `timestampMs=0` is a storage placeholder, not a target at the start of the video.
  `anchor.type="image"` applies to the whole screenshot and the legacy flat coordinate
  fields are null. `onText` is resolved only for point anchors. `cite` and
  `frameUrl` identify the attached frame/image. `frameUrl` is null for
  whole-video comments and when no image is available.
- `search_within_recording(id, query, limit?)` — semantic search across one clip's
  transcript turns and frame captions; returns top hits with timestamps and a
  `{recordingId}@{timestampMs}` cite.
- `get_frame(recordingId, timestampMs)` — the frame PNG nearest the timestamp as a 1-hour
  signed URL plus its caption.
- `get_audio_clip(recordingId, startMs, endMs)` — a 1-hour signed URL for the extracted
  audio segment. Screenshot clips have no audio; this returns
  `{ error: "audio_unavailable" }` instead of throwing.
- `list_artifacts(kind?, since?, limit?)` lists extracted URLs, errors, code
  snippets, file paths and ticket IDs. Filter by artifact kind or recording
  creation date. The default limit is 50 and the maximum is 200. To find a
  particular string, filter the returned values locally.

Both search tools default to 10 results and accept up to 50.
Use named arguments. Frame and audio tools take `recordingId`, while
`get_recording` and `search_within_recording` take `id`.

Signed URLs expire in one hour. Fetch them promptly.

## Upload a local screenshot

`upload_screenshot(imageBase64, mimeType, idempotencyKey, tags?)` uploads into
 the account authenticated by the MCP connection. Read the local file and
encode its bytes as standard base64 (no data URL prefix); a local path is not
accessible to the remote MCP server. Supported MIME types: `image/png` and
`image/jpeg`; maximum decoded size: 10 MiB. Use a UUID as `idempotencyKey`.
Tags are optional: at most 16 nonempty strings, each at most 40 characters.
Whitespace is trimmed and matching library tag casing is reused.

New screenshots start with a public link enabled. Anyone with the link can open the screenshot. Turn sharing off on the clip to revoke it.

The response includes `id`, saved `tags`, `uploadStatus: "uploaded"`,
`processingStatus`, `replayed`, `detailUrl`, and `shareUrl`. Upload confirmation
means the image is stored, not that AI processing has finished. Call
`get_recording(id)` for status, image URLs, and comments with image/point anchors.
Review URLs remain stable while the clip exists and sharing is enabled;
retention policies apply. A disabled share returns `shareUrl: null` on replay.

On connection loss or a transient upload failure, repeat the call with the
**same key, bytes, MIME type, and tags**. This resumes the upload or returns the
existing clip, without another quota charge or processing job. Reusing a key
with changed inputs returns `idempotency_key_conflict`. A revised screenshot
uses a new key. Keys are retained for the lifetime of the clip; never reuse
keys after deleting clips. Fix validation or quota errors before retrying.
