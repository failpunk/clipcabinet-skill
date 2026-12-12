# Consuming clips

## Comments first

Before summarizing, listing bugs, or answering "what's wrong here", check
`commentCount` / the `## Comments` section. If comments exist, read every one
and its attached frame/image — see SKILL.md's "Comments are the
highest-priority signal". A point anchor targets an exact location; an image
anchor applies to the screenshot as a whole. Both outrank anything you'd
infer yourself from the transcript or captions.

Use each comment's user-selected `type` as intent metadata. Do not reclassify
it from the prose: `bug`, `text_change`, and `feature` are deliberate labels;
`general` means no narrower intent was selected.

## Video vs screenshot

Branch on the `kind` field.

- `video`: has a transcript (turns with timestamps), multiple captioned frames,
  and signed videoUrl/audioUrl. Read the summary first, then the transcript.
- `screenshot`: no transcript, no audio. `get_recording` returns one captioned
  frame plus `imageUrl` (and `contextImageUrl` if the user captured a wider
  context image).

## When to look at pixels, not just captions

Frame and pin captions are a single downscaled vision summary with no OCR —
useful as a hint, not reliable for exact text or dense UI (see `Pitfalls.md`
for a concrete case where a caption was confidently wrong). View the actual
frame (`get_frame`'s PNG, `imageUrl`, or a comment's embedded pin image)
instead of trusting the caption whenever:

- a comment is pinned there (the whole point is precision),
- the caption describes a dense UI — a form, list, dropdown, table, or long
  page — where exact on-screen text matters,
- you are about to state a bug, an error message, or "what it says" as fact.

A caption-only pass is fine for a quick gist or for locating *which* moment
matters (`search_within_recording`); it is not sufficient once you are about
to assert something specific happened on screen.

## Citing

Cite a specific moment as `{recordingId}@{timestampMs}`. `search_within_recording`
and `list_artifacts` already return this cite; reuse it verbatim so the user can
jump to the spot.

## Ingesting as context

Read the summary for the gist and the transcript for what was said, but treat
frame captions and the summary as a *starting point*, not the final read —
verify against pixels per the rule above whenever precision matters. Artifacts
give the concrete links/errors/code without needing to look further.
