---
description: Create flashcards from a topic, notes, or the current conversation
argument-hint: "[set-name] [topic]"
---

Help the user turn the specified topic, pasted notes, or recent conversation into concise, atomic flashcards. Confirm or infer the target set name, draft clear `front`/`back` pairs following the minimum-information principle, and save them in a single batch with `add_cards` (or `POST https://cards.jaylol.com/v1/sets/{set}/cards` if running without MCP).
