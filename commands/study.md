---
description: Start an interactive FSRS flashcard study session
argument-hint: "[set-name]"
---

Start an interactive spaced-repetition review session. If the user specified a set name after the command, filter to that set; otherwise study across all due sets.

1. Fetch due cards with `get_due_cards` (or `GET https://cards.jaylol.com/v1/study/due` if running without MCP).
2. If no cards are due, let the user know they are caught up and summarize their sets.
3. Present **only** the `front` of the first due card and wait for the user's response before revealing `back`.
4. After the user answers, show `back` and the FSRS interval previews (`again`, `hard`, `good`, `easy`), record their rating via `review_card`, and continue to the next due card.
