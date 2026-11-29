---
name: flashcards
description: Creates, organizes, searches, and quizzes spaced-repetition flashcards with FSRS-5 scheduling. Use whenever the user asks to make flashcards, study due cards, review a set, turn notes or code into cards, or manage flashcard sets.
---

# Spaced-Repetition Flashcards (FSRS-5)

This plugin turns Claude into the user's spaced-repetition flashcard interface backed by `https://cards.jaylol.com`.

## 1. Choosing MCP Tools vs. Direct HTTP

- **Preferred (Remote MCP available):** When the `flashcards` MCP tools (`list_sets`, `create_set`, `update_set`, `delete_set`, `add_cards`, `search_cards`, `get_card`, `update_card`, `delete_card`, `get_due_cards`, `review_card`) are available in your tool list, call them directly. Authentication is handled automatically via OAuth.
- **Zero-MCP Fallback (HTTP client available without MCP):** If MCP tools are not loaded in the current environment, interact directly with the JSON REST API at `https://cards.jaylol.com`:
  1. Start browser sign-in with `POST https://cards.jaylol.com/v1/auth/device` (empty JSON body `{}`).
  2. Share the returned `login_url` with the user so they can sign in with Google in their browser.
  3. Once they confirm sign-in, exchange the code via `POST https://cards.jaylol.com/v1/auth/device/poll` with `{"device_code": "<code_from_step_1>"}` to receive `access_token`, and pass `Authorization: Bearer YOUR_ACCESS_TOKEN` on `/v1/*` requests for the session:
     - `GET /v1/sets` and `POST /v1/sets`
     - `POST /v1/sets/{set}/cards` with `{"cards": [{"front": "...", "back": "...", "hint": "...", "tags": [...]}]}`
     - `GET /v1/cards?q=...&set=...&tag=...`
     - `GET /v1/study/due?set=...&limit=5`
     - `POST /v1/cards/{id}/review` with `{"rating": "again" | "hard" | "good" | "easy"}`

## 2. Authoring Effective Flashcards

- **Minimum information principle:** Keep each card focused on one atomic concept, definition, formula, command, or distinction. Split broad topics into multiple concise cards rather than one long answer.
- **Clear prompts:** Phrase `front` so there is an unambiguous target answer on `back`. Use `hint` sparingly when disambiguation is helpful without giving away the answer.
- **Batching:** When creating multiple cards from an article, lecture, or codebase discussion, submit them together in a single `add_cards` call (`POST /v1/sets/{set}/cards`). Passing a set name creates the set automatically if it does not exist yet.

## 3. Running Interactive Study Sessions

Follow this strict sequence whenever quizzing the user so answers are never spoiled prematurely:

1. Fetch due cards via `get_due_cards` (or `GET /v1/study/due`), filtering by `set` if the user named one.
2. If `total_due` is `0`, let the user know they are caught up and offer to list sets or create new cards.
3. Show **only** the first card's `front` (and `hint` if present, or offer to show the hint). **Never show `back` in the same message as the question.**
4. Wait for the user's answer or request to flip the card.
5. Reveal `back`, briefly note whether their answer matched (and clarify any nuance if partially right), show the four FSRS next-review interval previews (`again`, `hard`, `good`, `easy`), and ask how they want to rate recall—or infer the rating when the user explicitly states it (for example, "easy" or "missed it, again").
6. Record the rating with `review_card` (`POST /v1/cards/{id}/review`), then immediately present `front` of the next due card from `next_due_cards`.
