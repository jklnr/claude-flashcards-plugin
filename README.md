# Flashcards Plugin for Claude

Spaced-repetition flashcards for Claude (`claude.ai`, Claude Desktop, mobile, and Claude Code) backed by [`flashcard-api`](https://github.com/jklnr/flashcard-api) with FSRS-5 scheduling.

Claude acts as the study and authoring interface: you can generate cards from conversations or notes, organize sets, search cards, and run one-card-at-a-time review sessions directly in chat.

## Setup

Install the plugin from the Claude plugin directory, or directly in Claude Code:

```text
/plugin install flashcards --marketplace jklnr/claude-flashcards-plugin
```

When you first list sets, add cards, or start a study session, Claude prompts you to sign in with Google via OAuth against `https://cards.jaylol.com`.

In environments where MCP is disabled or unavailable, the included `flashcards` skill falls back to the REST API at `https://cards.jaylol.com` using a browser sign-in link (`/v1/auth/device`).

## Commands

- `/flashcards:study [set-name]` — review due cards one at a time with FSRS-5 interval scheduling
- `/flashcards:add [set-name] [topic]` — turn a topic, notes, or discussion into cards in a set
- `/flashcards:sets` — list sets with total, new, learning, review, and due counts

You can also ask naturally in chat (for example, "make 5 flashcards in my Rust set from what we just debugged" or "quiz me on due Spanish cards").

## Self-Hosting

To point this plugin at your own [`flashcard-api`](https://github.com/jklnr/flashcard-api) deployment instead of `https://cards.jaylol.com`, update the URL in `.mcp.json` and `skills/flashcards/SKILL.md` to your own `PUBLIC_BASE_URL`.

## Privacy & Data Handling

See the [Privacy Policy](https://github.com/jklnr/claude-flashcards-plugin#privacy--data-handling):

- Authentication uses OAuth 2.1 / Google OpenID Connect on `https://cards.jaylol.com`. Passwords are never entered in chat or shared with the plugin.
- Flashcard sets, card content, and review history (`stability`, `difficulty`, timestamps, and ratings) are stored per user account on `https://cards.jaylol.com` solely to schedule reviews and serve your cards back to you.
