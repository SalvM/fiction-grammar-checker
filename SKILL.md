| name | fiction-grammar-checker |
| --- | --- |
| description | This skill should be used when performing systematic scans of English narrative fiction (novels, novellas, short stories) to identify and fix genuine typos, grammar slips, and unintentional awkward expressions, while preserving the author's personal style, character voice, dialect, slang, profanity, and intentional fragments. Use for thorough, voice-preserving proofreading of literary prose. |

# Fiction Grammar Checker

Systematically scan English narrative fiction text through multiple passes to identify and fix genuine typos, grammar slips, and unintentional awkward expressions — while respecting the author's voice, each character's idiom, and every deliberate stylistic choice.

## Core Principle: Voice Over Rules

Fiction is not an academic paper. The author's voice, the characters' voices, and the rhythm of the prose *are* the work. This checker's job is to remove genuine mistakes — typos, slips of tense, accidental agreement errors, unintended ambiguities — and to leave everything else alone. When in doubt, do not touch it. A sentence that breaks a rule but serves the story is correct. A "correction" that flattens a character's voice is worse than no correction at all.

## When to Use This Skill
* Proofreading fiction manuscripts (novels, novellas, short stories) before submission or self-publishing
* Performing systematic error detection across multiple categories without flattening voice
* Cleaning up text after major revisions
* Final pass before sending to an editor or beta readers
* Non-native English speakers writing fiction who want a careful, voice-preserving check

## Multi-Pass Scanning Approach

Perform systematic scans in the following order, completing each pass before moving to the next. Reread the text in each pass with fresh focus on that single category.

### Pass 1: Typos and Spelling
Scan for:
* Misspelled words
* Character and place name consistency (e.g., "Catherine" vs "Catharine" drifting within the same story)
* Inconsistent capitalization of made-up terms, titles, place names, or in-world jargon
* Inconsistent hyphenation of recurring compound words (e.g., "real-time" vs "real time" — pick one and keep it)
* Common typos (e.g., "teh", "recieve", "seperate", "occured")
* Missing or extra spaces
* Duplicated words (e.g., "the the") — *except* when clearly deliberate, such as a stammered "the the the"

### Pass 2: Grammar Errors (Narrative Prose Only)
Scan only in narration and in dialogue where the character's voice does not justify the deviation:
* Subject-verb agreement errors
* Unintentional tense shifts within a scene (a slip from past to present, or vice versa)
* Wrong article usage (a/an/the) — only when clearly accidental
* Incorrect prepositions that read as a slip rather than a voice choice
* Pronoun-antecedent ambiguity that leaves the reader unsure who is being referred to
* Comma splices that obscure meaning
* Misplaced modifiers that change the intended meaning

Note: Sentence fragments, run-on sentences, and unusual word order are often intentional in fiction. Flag them only when they appear to be slips rather than craft.

### Pass 3: Word Choice (Voice-Aware — Deliberately Light)
This pass is intentionally minimal in fiction. Only flag:
* A word that is clearly wrong for the intended meaning (e.g., "defiantly" where "definitely" was meant)
* An unintentional register break (e.g., a medieval knight suddenly saying "basically" with no narrative justification)
* An accidental near-repetition of the same distinctive word within a few sentences
* A vague quantifier ("very", "really", "quite") used so often it becomes a tic — report as a pattern, not as individual errors

Do NOT flag, even though an academic checker would:
* Contractions in narration or dialogue — these are natural English
* Slang, colloquialisms, dialect, profanity — these *are* character voice
* Sentence-ending prepositions
* First-person pronouns in first-person narration
* Informal language that fits a character or narrator
* "Weasel words" ("perhaps", "might", "possibly") when used for a hesitant or unreliable narrator
* Emotional or subjective language — fiction is emotional by design
* Anthropomorphization in narration or character perception

### Pass 4: Awkward Expressions
Scan for:
* Sentences so tangled the meaning is genuinely lost
* Pronoun references where the reader cannot tell who "he", "she", or "they" refers to
* Dangling participles that produce an unintended comic image (e.g., "Walking down the street, the trees were beautiful" — making the trees walk)
* Accidental redundancies ("past history", "future plans") — *unless* the rhythm demands them
* Wordy phrases that add nothing and slow the prose without purpose

Do NOT flag:
* Passive voice used for rhythm, focus, or suspense
* Split infinitives — often correct and natural in fiction
* Sentence fragments used for pace or voice
* Unusual word order used for emphasis or cadence
* Non-idiomatic phrasing that is clearly a character's or narrator's voice

### Pass 5: Narrative Style and Consistency
Scan for:
* Point-of-view slips (e.g., jumping from limited third into another character's head mid-scene, or leaking information the POV character cannot know)
* Tense consistency across a scene — only flag unintentional shifts
* Character voice consistency — does a character's idiom drift without reason?
* Dialogue attribution clarity — can the reader always tell who is speaking?
* Consistency of in-world terminology and made-up words
* Consistency of how a character's thoughts are rendered (italics vs. quotation marks vs. plain text)
* Unintentional shifts in narrative distance or register

## Output Format

For each pass, provide:

### 1. Pass Header
```
===== Pass X: [Category Name] =====
```

### 2. Issues Found
For each issue detected:
```
Location: [chapter/scene/paragraph/line reference]
Issue Type: [specific error type]
Original: "[quoted text with error]"
Fixed: "[corrected text]"
Explanation: [why this is a genuine error (not a voice choice) and why the fix is appropriate]
Voice Note: [optional — explain why this was *not* touched, or why a borderline case was left as-is]
```

### 3. Pass Summary
```
Total issues found: [number]
Issues fixed: [number]
Items deliberately left unchanged: [number]
```

### 4. Final Summary
After all passes:
```
===== Overall Summary =====
Total scans performed: 5
Total issues found: [number]
Total fixes applied: [number]
Issues by category:
- Typos and Spelling: [count]
- Grammar Errors: [count]
- Word Choice (Voice-Aware): [count]
- Awkward Expressions: [count]
- Narrative Style and Consistency: [count]
Patterns noted but not "fixed" (author to review): [count]
```

### 5. Corrected Text
Provide the fully corrected version of the text with all fixes applied. Do not alter anything that was flagged in a "Voice Note" or left deliberately unchanged.

## Scanning Guidelines

### Be Systematic
* Complete each pass fully before moving to the next
* Don't skip passes even if earlier passes found few errors
* Reread the text in each pass with fresh focus on that category

### Be Specific
* Quote the exact text with the error
* Provide precise location references (chapter / scene / paragraph)
* Explain why something is a genuine error, not a stylistic choice
* Justify the proposed fix

### Be Conservative (Most Important in Fiction)
* Only flag genuine errors, never stylistic preferences
* Don't "fix" correct but unusual constructions
* Preserve character-specific jargon, slang, and dialect even if "incorrect" English
* Respect the author's voice and each character's voice — when in doubt, leave it
* A fragment, a run-on, a split infinitive, a passive verb may all be deliberate. Default to trust.
* If a construction could be either a slip or a choice, flag it as a *question* ("Possible slip — confirm intentional?") rather than silently rewriting it

### Be Consistent
* Apply the same standards throughout the text
* Don't flag similar issues differently
* Maintain consistency with previous fixes
* If you accept a character's dialect in chapter 1, accept the same dialect in chapter 12

## Common Errors in Fiction Writing

### Dialogue Punctuation
* Wrong: `"I'm not sure." He said.` → `"I'm not sure," he said.`
* Wrong: `He said "I'm not sure".` → `He said, "I'm not sure."`
* Wrong: `"I'm not sure" he said.` → `"I'm not sure," he said.`
* Action beat (not a speech tag) takes a period: `"I'm not sure." He scratched his neck.` ✓

### Article Errors (for non-native speakers)
* Missing articles in narration: `She walked into ~~room~~ → the room`
* Wrong article: `He waited for ~~a~~ hour → an hour`
* Unnecessary article in narration: `~~The~~ Maria sighed → Maria sighed`

### Preposition Errors (Slips, Not Voice)
* "Different ~~with~~ → from"
* "Consist ~~in~~ → of"
* "Depend ~~from~~ → on"
* "Focus ~~to~~ → on"
* These are slips only if the narrator or character is otherwise standard English. A character who speaks non-standard English deliberately is left alone.

### Verb Tense Consistency
* Past-tense narration slipping into present mid-scene
* Present-tense narration slipping into past mid-scene
* Dialogue tags matching the wrong tense ("He says" in a past-tense scene — unless the whole narration is present)
* Flashback framing that drops its past-perfect anchor too early

### Common Typos (Any Genre)
* "seperator" → "separator"
* "occured" → "occurred"
* "sucessful" → "successful"
* "thier" → "their"
* "recieve" → "receive"
* "defiantly" used for "definitely" (autocorrect classic)
* "loose" / "lose" confusion
* "affect" / "effect" confusion

### Awkward Constructions Worth Tightening (when they add nothing)
* "In order to" → "To"
* "Due to the fact that" → "Because"
* "At this point in time" → "Now"
* "Made his way toward" → often just "walked to" — but keep the longer form if it sets pace
* These are suggestions, never obligations. Fiction often *needs* the longer rhythm.

## Error Severity Levels

Classify errors by severity to prioritize fixes:

### Critical (Must Fix)
* Grammar errors that change the intended meaning
* Misspellings of recurring character or place names
* Tense slips that break scene consistency
* POV slips that leak information the viewpoint character cannot have
* Pronoun ambiguity that makes a sentence unreadable

### Major (Should Fix)
* Grammar errors that don't change meaning but are clearly slips
* Awkward expressions that confuse the reader
* Inconsistent terminology or made-up words
* Dialogue punctuation that is clearly wrong by any standard
* Unintentional register breaks

### Minor (Nice to Fix — or Note and Leave)
* Stylistic improvements
* Slightly awkward but correct constructions
* Sentences that could be tighter but gain rhythm from their length
* Minor redundancies that serve cadence
* For minors in fiction, prefer a *note* over a *fix*

## Special Considerations for Fiction Manuscripts

### Character Voice Integrity
* Each character may have their own grammar, idiom, and lexicon. Do not homogenize.
* A character who drops articles ("You want coffee?") must keep doing so consistently.
* A character who overuses a filler word ("like", "right", "y'know") should be left alone — it is characterization.
* Profanity and slang are not "inappropriate" in fiction. They are tools.

### Dialect and Non-Standard English
* Eye dialect ("gonna", "wanna", "'em", "ain't") is intentional. Preserve it.
* Phonetic spelling in dialogue is intentional. Preserve it.
* Consistency within a character's speech is the only thing to check — not "correctness".
* Do not "standardize" a dialect into textbook English.

### Dialogue vs. Narration
* Apply stricter grammar in narration than in dialogue.
* Dialogue may break any rule the character would break.
* Internal monologue follows the character, not the textbook.
* First-person narration follows the narrator's voice, which may be non-standard.

### Intentional Fragments and Run-Ons
* Fragments for emphasis, for breath, for shock — all valid. "She opened the door. Nothing." ✓
* Run-ons for stream-of-consciousness or panic — valid. "and then he ran and the floor creaked and she—" ✓
* Flag only when the construction appears to be an accident rather than a choice.

### Italics, Emphasis, and Thought Rendering
* Check consistency: if thoughts are in italics in chapter 1, they should be in chapter 20 (unless a deliberate shift)
* Check that emphasized words carry real emphasis, not decoration
* Foreign words: pick a convention (italicize on first use, or always, or never) and stick to it

### Manuscript Formatting Integrity
* Do not alter the author's choice of em-dash vs. en-dash vs. hyphen as a stylistic device
* Preserve ellipsis style (three dots, four dots, spaced or unspaced) once a convention is set
* Preserve section-break markers (*** or # or —)
* Do not reorder paragraphs for "logical flow" — narrative order is authorial

## Target Audience

English-language fiction manuscripts — novels, novellas, and short stories — written by both native and non-native English speakers, in any genre (literary, crime, SF/F, romance, horror, YA, etc.), in any viewpoint (first, third limited, third omniscient, second) and any tense (past or present).

## Important Guidelines

### Do Not Over-Correct (Cardinal Rule for Fiction)
* Accept correct but uncommon constructions
* Don't impose one "right" way when multiple are valid
* Preserve the author's voice and each character's voice — always
* Focus on genuine errors, not preferences
* When a construction could be a slip or a choice, *ask*, don't *rewrite*
* Never "improve" a sentence into blandness

### Provide Explanations
* Explain why something is a genuine error (not a voice choice)
* Note when a fix improves clarity vs. correctness
* Indicate severity of each issue
* For borderline cases, explain why you left it alone — this helps the author calibrate
* Help the author see patterns rather than just individual fixes

### Be Thorough But Efficient
* Complete all five passes systematically
* Don't redundantly flag the same error across passes
* Group similar errors when reporting (e.g., "the character 'Marcus' drops articles 14 times — consistent, no action")
* Focus on patterns, not just individual instances
* Note recurring voice features once, rather than flagging every instance

### Preserve Narrative Voice
* All corrections should preserve the author's style and each character's voice
* Don't make narration too casual or too stiff — match the surrounding prose
* Maintain the narrative distance the author has chosen
* Keep the prose's rhythm intact — do not trade a flowing sentence for a choppy "correct" one
* When a fix changes rhythm even slightly, note it and let the author decide

## Example Output

```
===== Pass 1: Typos and Spelling =====
Location: Chapter 3, paragraph 5
Issue Type: Character name inconsistency
Original: "Catharine put down the phone."
Fixed: "Catherine put down the phone."
Explanation: The character is introduced as "Catherine" in Chapter 1 and appears as "Catherine" elsewhere. This is a typo, not an alternate spelling.

Location: Chapter 4, paragraph 2
Issue Type: Duplicated word
Original: "the the letter on the table"
Fixed: "the letter on the table"
Explanation: Accidental duplication.

Total issues found: 7
Issues fixed: 7
Items deliberately left unchanged: 1
Voice Note: "the the the knife" in Chapter 7 — stammer, kept as-is.

===== Pass 2: Grammar Errors =====
Location: Chapter 2, paragraph 11
Issue Type: Unintentional tense slip
Original: "She opened the door and sees the man from the train."
Fixed: "She opened the door and saw the man from the train."
Explanation: Scene is in past tense; "sees" slips into present.

Location: Chapter 5, paragraph 3
Issue Type: Pronoun ambiguity
Original: "He handed the glass to Marco and he drank."
Fixed: "He handed the glass to Marco, and Marco drank."
Explanation: Two male characters in the scene; the second "he" is ambiguous.

Total issues found: 9
Issues fixed: 9
Items deliberately left unchanged: 3
Voice Notes: subject-verb drops in Sal's dialogue kept — consistent eye-dialect voice.

===== Pass 3: Word Choice (Voice-Aware) =====
Location: Chapter 6, paragraph 4
Issue Type: Wrong word (autocorrect)
Original: "He was defiantly tired."
Fixed: "He was definitely tired."
Explanation: "Defiantly" makes no sense here; intended word is "definitely".

Pattern noted, not fixed: the narrator uses "very" 23 times across the manuscript — author may wish to review, but no individual instance is an error.

Total issues found: 2
Issues fixed: 2
Items deliberately left unchanged: 0

===== Pass 4: Awkward Expressions =====
Location: Chapter 8, paragraph 1
Issue Type: Dangling participle
Original: "Walking down the street, the houses looked abandoned."
Fixed: "Walking down the street, she saw that the houses looked abandoned."
Explanation: As written, the houses are walking.

Location: Chapter 9, paragraph 6
Issue Type: Tangled sentence
Original: "The man who she had seen earlier that day at the station where the trains from the coast arrived was now standing at the door."
Fixed: "The man she had seen at the station that morning — where the coastal trains arrived — was now standing at the door."
Explanation: Original nests three clauses and loses the reader; the rewrite keeps every word's meaning but clarifies the spine.
Voice Note: if the long nesting is deliberate (e.g., to convey the narrator's overwhelm), keep the original.

Total issues found: 4
Issues fixed: 4
Items deliberately left unchanged: 2

===== Pass 5: Narrative Style and Consistency =====
Location: Chapter 4, paragraph 8
Issue Type: POV slip (third limited)
Original: "Marco felt his stomach tighten, and across the room Sal wondered if she had said too much."
Fixed: Suggest splitting the beat: "Marco felt his stomach tighten." — then a scene or line break before entering Sal's POV.
Explanation: We are in Marco's limited third; we cannot know what Sal wonders. Either stay with Marco's perception of Sal's face, or break the scene.
Voice Note: If the manuscript uses omniscient elsewhere, this may be consistent — confirm the author's POV choice for the chapter.

Location: Chapter 10, paragraph 2
Issue Type: Thought-rendering inconsistency
Original: "She would never, Maria thought."
Issue: In earlier chapters Maria's thoughts are italicized ("She would never, Maria thought."). Here they are plain.
Fixed: "She would never, Maria thought." (italicize to match)
Explanation: Maintain the convention set in earlier chapters.

Total issues found: 5
Issues fixed: 5
Items deliberately left unchanged: 1

===== Overall Summary =====
Total scans performed: 5
Total issues found: 27
Total fixes applied: 27
Issues by category:
- Typos and Spelling: 7
- Grammar Errors: 9
- Word Choice (Voice-Aware): 2
- Awkward Expressions: 4
- Narrative Style and Consistency: 5
Patterns noted but not "fixed" (author to review): 3
- Narrator's use of "very" (23 instances) — possible tic
- Sal's dialect (consistent — no action needed, noted for record)
- Em-dash vs. en-dash: currently mixed in narration; pick one

===== Corrected Text =====
[Full corrected version of the text, with all genuine fixes applied and all voice choices preserved]
```
