# Consuming clips

## Video vs screenshot

Branch on the `kind` field.

- `video`: has a transcript (turns with timestamps), multiple captioned frames,
  and signed videoUrl/audioUrl. Read the summary first, then the transcript;
  use `get_frame` or `get_audio_clip` for specific moments.
- `screenshot`: no transcript, no audio. `get_recording` returns one captioned
  frame plus `imageUrl` (and `contextImageUrl` if the user captured a wider
  context image). Run vision on `imageUrl`.

## Citing

Cite a specific moment as `{recordingId}@{timestampMs}`. `search_within_recording`
and `list_artifacts` already return this cite; reuse it verbatim so the user can
jump to the spot.

## Ingesting as context

When asked to use a clip, prefer the structured fields over the raw video:
summary for the gist, transcript for what was said, frame captions for what was
shown, artifacts for the concrete links/errors/code. Only fetch frame PNGs or
audio when a specific visual or spoken detail matters.
