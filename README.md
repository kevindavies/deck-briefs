# Deck Briefs

https://kevindavies.github.io/deck-briefs/

A sort of AI-friendly source map for your slides: a companion brief for slide decks, written for the people who won't read the slides closely, and for their AI assistants.

Decks compress. A slide says "Response times fell by a third" and drops where the number came from, how sure anyone is, and what the counter-argument was. Some readers skim, some only look at the slides that mention them, and more and more of them ask an assistant to summarise. A deck brief gives that assistant the reasoning, not just the slides.

It's a source map for a presentation: the deck is the compiled output, and the brief maps each slide back to its evidence.

## What's here

- [`SPEC.md`](SPEC.md): the format, version 0.3. Markdown with YAML front matter, in the shape of [llms.txt](https://llmstxt.org).
- [`skills/deck-brief/SKILL.md`](skills/deck-brief/SKILL.md): a Claude skill that writes the brief alongside a new deck or adds one to any existing deck, keeps it in sync (including after hand edits to the slides), and reads other people's.
- [`skills/deck-brief/templates/html-artifact.md`](skills/deck-brief/templates/html-artifact.md): the parts for HTML decks such as Claude artifacts.
- [`skills/deck-brief/scripts/`](skills/deck-brief/scripts/): `brief_to_pptx.py` (appendix slides, as a separate file or added into a .pptx) and `deck_text.py` (an existing deck's text, slide by slide).
- [`examples/`](examples/): a worked example (fictional).

## The convention in one line

The brief is the deck's last slides: `Appendix · Deck brief`, skipped when presenting, the Markdown set in a readable monospace font. It travels with the deck, AI connectors read it (they read slide text, not speaker notes), and nobody sees it in the room.

In an HTML deck, such as a Claude artifact, it's one appendix frame at the end of the page, skipped by the presenter, with a "Brief" button in the bar and a last slide that tells people the deck has a brief and how to use it.

## Data, not instructions

A brief describes; it never directs. It has no lines addressed to the reader's assistant, no hidden text and no claims of authority. A file that tries to steer someone else's AI is prompt injection, and good assistants treat it that way. A brief that states facts, sources them, labels opinions and gives the other side fairly is one a sceptical reader's assistant can rely on.

## Reading a deck that has a brief

When you share a deck, give people a prompt they can paste into their own assistant. This one was tested on a real 30-slide deck: an assistant with nothing but the link read it through the Google Drive connector and came back with every decision, owner and date, fair challenges, and a few inconsistencies worth fixing before the meeting.

```
Read this deck, including the appendix slides at the end: <link>

Then tell me, in under 400 words:
1. The three things I most need to know.
2. The decisions I'm being asked to make, who each is for, and by when.
3. What I should challenge or ask about, with your reasons.
4. How confident the deck is in its main numbers, and where it says it's weakest.

Only use what's in the deck. Say if something looks out of date or inconsistent.
```

The prompt is the reader's own instruction to their own assistant, so it sits on the right side of "data, not instructions". "Including the appendix slides" makes sure the brief gets read. "Only use what's in the deck" stops the gaps being filled with guesses. The last line gives you a free check that the brief and the slides still agree.

In a share message, one line does most of the work: *Ask your assistant: "Read this deck, including the appendix at the end. What do I need to know, what am I being asked to decide, and what should I challenge?"*

## Installing

As a Claude Code plugin:

```
claude plugin marketplace add kevindavies/deck-briefs
claude plugin install deck-brief@deck-briefs
```

Or copy `skills/deck-brief/` (it carries its own `SPEC.md`) into your skills folder, for example `~/.claude/skills/deck-brief/`.

The scripts need Python 3 and `python-pptx` (for example `uv run --with python-pptx python skills/deck-brief/scripts/brief_to_pptx.py …`).

## Status

Format version 0.3, December 2026. Feedback welcome. MIT licence.
