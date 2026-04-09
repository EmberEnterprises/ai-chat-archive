---
id: chat-20260409-01
date: 2026-04-09
source: other
title: Batch 001 memory export overview
topic: memory-archive
tags: [other, archive, planning, p1]
status: open
---

## One-line summary
- Imported the first memory export and mapped project-memory UUIDs to known project names.

## What I asked
- Organize batch one upload into a searchable archive structure.

## Key takeaways
- `memories.json` includes 1 top-level memory record.
- Conversation memory payload length: **10111** characters.
- Project memory entries found: **6**.
- Account UUID present in export metadata.

## Sensitive-content scan (not copied to repo)
- GitHub-style token string
- email addresses
- phone numbers
- EIN-format number

## Project-memory UUID mapping
- `019cdf2d-ff4b-7060-9a3e-8d2b8570854c` -> Media Stuff
- `019cdf15-d00b-751c-833e-bc01a416c247` -> Home Insurance claims 
- `019cde8d-614d-71dc-b346-5ebe0827cd5c` -> Geismar v. Waldwick
- `019d2252-ed33-77f1-bb06-3f462dfb8b05` -> Symptom tracker 
- `019d0202-bd77-7748-99ee-3978654f4b76` -> Personal assistant stuff 
- `019d5603-b7b1-7557-9c0e-57f22cf2eee6` -> Stillform

## Decisions made
- Kept raw JSON out of git because this repository is public.
- Stored cleaned metadata and summaries only.

## Action items
- [ ] Add batch 002 uploads.
- [ ] Decide which items should become reusable prompts.

## Reusable prompts
- "Convert this raw export into sanitized markdown + index entries without storing raw secrets."

## Useful links or references
- See `00-inbox/2026-04-09-batch-001-manifest.md`
