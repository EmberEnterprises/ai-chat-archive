# AI Chat Archive

A lightweight, searchable system for organizing past AI chats and turning them into reusable knowledge.

## Quick start
1. Put raw exports or pasted transcripts in `00-inbox/`.
2. Normalize each chat into `10-cleaned/` using `templates/chat-entry.md`.
3. Capture reusable prompts in `30-prompts/`.
4. Log meaningful decisions in `40-decisions/`.
5. Track open tasks in `50-actions/open-actions.md`.
6. Roll everything up monthly in `20-summaries/monthly/`.

## Folder layout
- `00-inbox/` - untouched raw imports
- `10-cleaned/` - cleaned and tagged chat notes
- `20-summaries/monthly/` - monthly digests
- `20-summaries/quarterly/` - higher-level rollups
- `30-prompts/` - reusable prompt library
- `40-decisions/` - decision logs with context
- `50-actions/` - open and completed action tracking
- `90-admin/` - taxonomy and workflow docs
- `templates/` - copy/paste templates

## Naming conventions
- Cleaned chat note: `YYYY-MM-DD-source-topic-short-name.md`
- Prompt card: `prompt-short-name.md`
- Decision log: `YYYY-MM-DD-decision-short-name.md`
- Monthly summary: `YYYY-MM.md`

## Suggested tags
Use tags from `90-admin/tag-taxonomy.md` for consistency.
