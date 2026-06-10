---
name: clipcabinet
description: Use when the user references a ClipCabinet clip or link, asks to pull context from a screen recording or screenshot, or wants to search their ClipCabinet library. Teaches the agent to find, read, ingest, and cite clips via the ClipCabinet MCP tools, with a Markdown-export fallback when there is no live connection.
---

# Using ClipCabinet clips

ClipCabinet turns screen recordings and screenshots into AI-readable "clips".
Each clip carries a transcript, captioned frames, a summary, and extracted
artifacts (links, errors, code, file paths, tickets). Use this skill to find,
read, and cite clips as context.

## How to reach clips

Primary path: the ClipCabinet MCP server (seven tools). If no MCP connection is
available, use the fallback: append `.md` to any clip or share URL to read its
transcript, summary, and artifacts as Markdown (for example `/s/<token>.md`).

## Tools, and when to use each

| Tool | Use it to |
| --- | --- |
| `search_recordings` | Find a clip by meaning. Start here for "find the clip about X". |
| `get_recording` | Ingest one clip fully: transcript, frames, artifacts, signed URLs. |
| `search_within_recording` | Find the moment inside one clip; returns a `{recordingId}@{timestampMs}` cite. |
| `get_frame` | Get a frame PNG (signed URL) + caption to run vision on. |
| `get_audio_clip` | Get a signed URL for an audio segment `[startMs, endMs]`. |
| `list_recordings` | Browse or filter the library by `kind` (`video` or `screenshot`). |
| `list_artifacts` | Cross-clip search of every URL, error, code snippet, file path, or ticket id. |

See `references/mcp-tools.md` for arguments and output shapes.

## Core workflows

- "Use this clip" / a clip link or id is given: call `get_recording`, then read
  the summary, transcript, and artifacts.
- "Find a clip about X": `search_recordings`, then `get_recording` on the best
  hit.
- "Where did they say or show X": `search_within_recording`, cite the moment as
  `{recordingId}@{timestampMs}`, and `get_frame` for the visual.
- "What links / errors / code did they show": `list_artifacts`.

See `references/consuming-clips.md` for video-vs-screenshot handling and citing.

## Connecting

If the MCP tools are not available, the user must connect first: mint an API
token in ClipCabinet Settings then API tokens, and add the ClipCabinet MCP
server to this client. See `references/connecting.md`, or the user can open
`/docs/mcp` on clipcabinet.com.
