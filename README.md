# ClipCabinet skill

Find a recording, inspect the exact frame behind a comment, or upload a screenshot from your agent. [Read the MCP setup guide](https://clipcabinet.com/docs/mcp).

## Install

Copy SKILL.md, Pitfalls.md and the references directory together into ~/.claude/skills/clipcabinet/ for Claude Code. For a single-file version, use the [portable skill](https://clipcabinet.com/skill).

Choose the intended space in ClipCabinet before creating an API token under Settings. Keep the token in your client's secret store. A public share with .md appended works without MCP while sharing is enabled. Treat the link as sensitive.

## Try a read-only review

Ask your agent to find a sample recording by title, read its comments, inspect each attached frame and report any visible error with a timestamp. Ask it to flag missing evidence and leave all clips unchanged.

New screenshot uploads enable public links by default. Remove sensitive details before uploading.
