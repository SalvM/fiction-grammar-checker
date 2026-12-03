# Fiction Grammar Checker (English)

A systematic, **voice-preserving** proofreading skill for English narrative fiction — novels, novellas, and short stories. It finds genuine errors (typos, tense slips, agreement mistakes, unintended ambiguities) and leaves everything else alone.

Built for texts with a strong personal style, character-specific jargon, dialect, and slang — where a normal grammar checker would flatten the prose into correctness.

## Why this exists

This skill is adapted from the excellent [grammar-checker skill in minhuw/claude-writer](https://github.com/minhuw/claude-writer/tree/main/skills/grammar-checker), which is designed for academic CS papers. The multi-pass architecture, output format, and conservative philosophy are preserved; the academic-specific rules (no contractions, no slang, formal register) are inverted for fiction, where contractions, slang, fragments, and profanity are *character voice*, not errors.

The original is MIT licensed (© Minhu Wang); this adaptation is likewise MIT.

## Core principle: Voice Over Rules

> A sentence that breaks a rule but serves the story is correct. A "correction" that flattens a character's voice is worse than no correction at all.

When a construction could be a slip or a choice, the skill **asks, it doesn't rewrite**.

## How it works — five passes

1. **Typos and Spelling** — including character/place name consistency and in-world terminology
2. **Grammar Errors** — narrative prose only; dialogue is exempt when the character's voice justifies it
3. **Word Choice (Voice-Aware)** — deliberately light: flags only wrong-meaning words, unintended register breaks, and tics as patterns
4. **Awkward Expressions** — only what genuinely confuses the reader (dangling participles, lost pronouns, tangled sentences); passive voice, fragments, and split infinitives are left alone
5. **Narrative Style and Consistency** — POV slips, tense consistency, character voice drift, dialogue attribution, thought-rendering conventions

Every report ends with an overall summary, with each untouched borderline case explained in a **Voice Note**.

## Usage

### As a Claude Code skill
Copy `SKILL.md` into your project's `skills/fiction-grammar-checker/` folder (or the equivalent location for your Claude setup).

### As a plain prompt (Claude artifact / any chat)
Paste the whole content of `SKILL.md` at the start of the conversation or the artifact, then provide your manuscript text. No skill support needed — the file is written to work as a standalone prompt.

## Output format

Per pass: header, issues (`Location / Issue Type / Original / Fixed / Explanation / Voice Note`), pass summary. Then an overall summary with counts by category, patterns deliberately not "fixed", and the corrected text.

## License

MIT. Based on [minhuw/claude-writer](https://github.com/minhuw/claude-writer) (MIT, © Minhu Wang).

---

*An Italian version of this skill lives in the companion repository [fiction-grammar-checker-it](https://github.com/SalvM/fiction-grammar-checker-it).*
