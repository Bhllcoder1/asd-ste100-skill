---
name: asd-ste100
description: Write, rewrite, and review technical text in ASD-STE100 Simplified Technical English (STE). Use when the user asks for STE, ASD-STE100, simplified technical English, controlled language, or wants maintenance manuals, procedures, warnings, or safety instructions made clear and unambiguous for non-native English readers.
---

# ASD-STE100 Simplified Technical English

ASD-STE100 is a controlled language specification (originally for aerospace maintenance documentation). It has two parts: **writing rules** and a **dictionary** of approved words. This skill applies the core rules. It does not reproduce the official dictionary, which is copyrighted by ASD. For compliance checks, tell the user to verify against the current official issue at https://www.asd-ste100.org.

## Instructions

### Step 1: Identify the text type
- **Procedure** (steps the reader does) or **description** (facts, how something works)? Limits differ.
- Mode: write new text, rewrite existing text, or review and report issues.

### Step 2: Apply the core rules

**Sentences**
- Procedures: max 20 words per sentence. Descriptions: max 25 words.
- One instruction per sentence. One topic per paragraph; max 6 sentences per paragraph.
- Use the imperative for commands: "Remove the cover." Not "The cover should be removed."
- Use the active voice. Passive only in descriptions when needed, and rarely.
- Keep the same word order: subject, verb, object. Put conditions first: "If the light is on, replace the lamp."
- Write warnings and cautions as separate, clearly marked, simple commands, placed before the step they apply to. Give the reason after the command.

**Words**
- One word, one meaning, one part of speech. Do not use a word as a different part of speech than approved.
- Prefer a short, common word: "use" not "utilize", "start" not "commence", "stop" not "terminate".
- Use approved technical names consistently. Do not swap synonyms for variety.
- Do not use phrasal verbs or idioms ("check out", "back off", "in the event that").
- Do not use contractions or slang.
- Use articles (the, a) and keep nouns clear. Avoid long noun clusters (max 3 nouns in a row). Rewrite as "the pressure switch of the hydraulic pump".

**Verbs and tenses**
- Allowed: infinitive, imperative, simple present, simple past, simple future, past participle as adjective.
- Avoid: continuous and perfect tenses, subjunctive, and -ing forms used as verbs ("is removing"). Gerund-like -ing words only as approved nouns or adjectives.
- Do not use "should" for instructions. Use "must" for required actions, "can" or "may" for possibility, as the specification defines.

**Numbers and format**
- Use numerals for numbers. Put the unit after the value with a space. Use standard unit symbols.
- Use lists for steps. Use a numbered list for ordered procedures.

### Step 3: Output
- **Write or rewrite:** give the STE text only, then a short list of the main changes.
- **Review:** give a table with: original sentence, rule broken, suggested STE rewrite.
- Flag any word whose approved status you are unsure of. Say "check against the official dictionary" and do not guess.

### Step 4: Language of the answer
- STE is English only. Always write the STE text in English, even if the user writes in another language.
- If the user writes in another language (for example Turkish), add a full translation of the STE text in the user's language, directly after the English text. The translation is normal prose, not STE.
- Write the notes, the list of changes, and the review table explanations in the user's language. Keep the original sentences and the STE rewrites in English.
- If the source text is not English, first translate its meaning to English, then write STE. Tell the user when a meaning is unclear.

### Step 5: Examples

| Not STE | STE |
|---|---|
| The cover should be removed by the technician prior to inspecting the unit. | Remove the cover. Then examine the unit. |
| Make sure that you don't touch the hot surface. | WARNING: DO NOT TOUCH THE HOT SURFACE. IT CAN CAUSE BURNS. |
| After having completed the test, the engine is shut down. | After the test, stop the engine. |
| Utilize the hydraulic pump pressure switch assembly. | Use the pressure switch of the hydraulic pump. |

## Notes
- STE improves clarity. It is not a guarantee of full compliance without a check against the official dictionary or a checker tool.
- The skill works for other languages only as a style guide. The specification itself is for English.
