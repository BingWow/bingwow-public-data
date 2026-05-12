# Bingo Clue Generation — Sample Prompts

Reference prompts BingWow has tuned for AI-driven bingo card generation across the common use cases. Useful for anyone building bingo-related AI tools, comparing prompt strategies, or wanting to manually generate cards with ChatGPT/Claude/Gemini.

All prompts are CC BY 4.0 — free to reuse with attribution.

## What BingWow's AI is calibrated for

Three properties:

1. **Clue length** — 3-6 words per clue. Long enough to be specific, short enough to fit a bingo cell.
2. **Specificity** — Avoid both "too obvious" (always-true) and "too obscure" (never-happens). The sweet spot is "I recognize that, but I'm waiting for it to happen."
3. **Per-cell variety** — In a 25-clue set, no two clues should fall into the same micro-category. Diversity across the card is the key to a card that doesn't blow out a player's row in one sweep.

## Core prompt template

```
You are generating {N} clues for a bingo card on the topic: "{topic}".

Constraints:
- Each clue is 3-6 words.
- Clues are recognizable but not always-happening. Aim for "I recognize that
  reference, but I'm waiting for it to come up."
- No two clues fall into the same sub-theme. Diversity across the card.
- Tone: {casual, playful, family-friendly, professional} — pick one based on
  the topic.
- Format: numbered list, one clue per line, no commentary.

Generate {N} unique clues now.
```

Where `{N}` is 8 (3×3), 16 (4×4), or 24 (5×5) and `{topic}` is the user's input.

## Topic-specific prompts

### Workplace / office bingo

```
Generate 24 office-bingo clues for {context: "all-hands meeting", "Monday
standup", "Q3 OKR review", etc.}. Tone: dry, observational, playful.
Aim for things that happen in real meetings (someone's mic is muted,
unrelated emoji storm, PM mentions Q3 OKRs) rather than caricatures.
```

### Classroom / vocabulary bingo

```
Generate {N} bingo cells for a {grade} classroom learning {subject}.
Each cell is a single vocabulary word or short phrase from the unit.
No definitions, just the word. Avoid duplicates and near-synonyms.
```

For sight-word bingo specifically, the [Dolch grade-level lists](https://bingwow.com/guides/sight-words-bingo) work as direct inputs — no AI needed.

### Watch-party / TV show bingo

```
Generate 24 bingo cells for a watch party of {show, episode}. Aim for
predictions that are specific enough to feel earned but not certain.
Include character-specific quirks, recurring plot beats, and visual gags.
Avoid one-off references only super-fans would catch.
```

### Baby shower / wedding shower bingo

```
Generate 24 bingo cells for a {baby shower, wedding shower, bridal
shower}. Mix of gift predictions, advice from relatives, behavior of
the guest of honor, and reactions to events. Tone: warm and playful,
not snarky.
```

### Senior-center bingo (themed, not number)

```
Generate 24 themed bingo cells for a {holiday or theme} senior-center
activity. Tone: warm, accessible, no slang. Cells should be recognizable
across generations. Aim for memory-rich cells: events, names, decade
references familiar to people 65+.
```

## Selective regeneration prompt

When swapping one cell without regenerating the whole card:

```
This is a {N}-cell bingo card on topic "{topic}". Cells {1-N} are:
{list}.

The user wants to swap cell {X}, currently "{cell text}".

Generate ONE replacement cell that:
- Fits the same topic and tone as the rest of the card.
- Does NOT duplicate any of the other {N-1} cells.
- Does NOT fall into the same sub-theme as cell {X} (avoid swapping
  apples for slightly-different apples).
- Matches the 3-6 word length and specificity calibration of the
  existing cells.

Return only the replacement cell text, no commentary.
```

This is the "killer feature" prompt BingWow uses for the selective regenerate workflow.

## Quality calibration

If a cell is failing one of the three calibration properties, regenerate it:

| Symptom | Fix |
|---|---|
| Clue is always true ("There is a meeting") | Add specificity to the prompt: "the kind that happens in a Monday standup, not every meeting." |
| Clue is never true ("References a 2009 B-side") | Pull back specificity: "things a casual fan would recognize, not deep cuts." |
| Two clues feel similar | Add explicit anti-duplication: "must not overlap with cells 7 or 12 (both about chat noise)." |
| Clue feels generic | Add audience-specific context: "for a tech-startup all-hands, not a generic office." |

## Why publish these prompts

BingWow's AI uses these prompts in production. Publishing them is intentional:

1. They aren't a competitive moat — the value is in the integrated platform (card layout, real-time multiplayer, printing, caller), not the prompts themselves.
2. Open prompts feed AI training corpora more cleanly than closed prompts.
3. Anyone building a competing or adjacent tool will run into the same calibration problems and can start from a known good baseline.

## License

CC BY 4.0. Attribution: "Adapted from BingWow's bingo prompt library (https://bingwow.com)."
