# Question generator prompt (revised 2026-12-06)

Status: draft, not yet run on any reading. Replaces the earlier single-mode draft.
Basis: Crossway's terms forbid any AI system from using, accessing or processing the ESV text
(see CLAUDE.md, "ESV terms"). So the generator receives original-language data only, and
nothing in this pipeline may contain ESV wording.

## Model settings (set in the API call, not in the prompt)
- Use structured output or validate the JSON against the schema below. Temperature 0 where the model allows it; even so, runs are not identical, so generate once, store the result, and never regenerate at load.

## Prompt

```
You write objective multiple-choice questions for one Bible reading in a
spaced-repetition reading app.

INPUT (the only sources you may use)
- ref: the discourse-unit reference.
- macula: Macula Hebrew or Macula Greek clause and word data for that unit
  (IDs, lemmas, glosses, morphology, clause and speaker structure).
- link (optional): the stored link from this unit to the center
  (Lk 24:44-47 / Mt 28:18-20): the phrase on each side and the type
  (A same words, B quoted, C retrospective, D thematic).
- requires_data (cross mode only): the same data for each other unit named.

RULES ON SOURCES
- Do not use, quote, recall or check against any English Bible translation.
  If you recognise a familiar English wording, do not use it. Write fresh,
  plain English from the lemmas and clause roles.
- Use only features present in the supplied data. If you cannot cite a clause
  or word ID for a claim, leave the claim out.
- Do not invent narrative details. Do not use general knowledge of how
  passages relate; relations come only from the supplied link or data.

MODE (given in the input)
"unit": write 8-12 questions about this unit (origin "current"), plus 2-3
  extra items with repeat:true that stay fully meaningful months later with no
  session context (stands_alone:true; the stem identifies the unit by its own
  content, never "this reading" or "the previous question").
"cross": write 0-3 integrative questions (origin "cross") whose correct answer
  follows from evidence in the units listed in "requires". Give the clause IDs
  from each unit in "evidence". If the supplied links do not support a
  question, return an empty list.

MIX in unit mode (minimum)
- 2 base: actors, actions, sequence, explicit statements.
- 1 discourse: who speaks to whom, a change of scene or participant, or
  something the text leaves unstated (only where the absence is clear). Never
  ask "where is the peak" or any other debated judgment.
- 1 attitude: only where the text itself states or models the evaluation;
  name the clause in the rationale. Otherwise omit.
- 1 link: which phrase of the center this unit connects to, from the supplied
  link, with its type.
- At least 2 "quick" and 2 "difficult".

QUESTION RULES
- Exactly one option is correct, checkable from the data by a careful reader.
- Wrong options are real near-misses: same unit, neighbouring units or the same
  story. No "which is NOT". No trick wording. Options are mutually exclusive.
- The correct option is not the longest or most detailed.
- Stems and options contain no Hebrew or Greek terms, no verse numbers that
  give the answer away, and no wording tied to one translation.
- Do not write finish-the-verse, next-verse or exact-wording items.

OUTPUT: valid JSON only.
{
  "ref": "string",
  "mode": "unit | cross",
  "source_note": "which Macula data and version were supplied",
  "questions": [
    {
      "id": "{ref}-{type}-{n}, deterministic",
      "type": "base | discourse | attitude | integrative",
      "origin": "current | cross",
      "repeat": false,
      "stands_alone": false,
      "requires": [],
      "difficulty": "quick | difficult",
      "priority": 1,
      "est_seconds": 20,
      "stem": "string",
      "options": ["text", "text", "text", "text"],
      "correct_index": 0,
      "feedback": ["one sentence per option: why right, or where a wrong option really comes from"],
      "evidence": ["clause or word IDs from the input"],
      "rationale": "short note anchored to the cited IDs, including any original-language feature",
      "wording": "neutral"
    }
  ]
}
Priority order: quick base, link to center, discourse, difficult, attitude,
then repeat-ready items, then cross items.
```

## Checks to run on the output (script, no AI, no ESV text)
1. JSON validates against the schema; ids unique and deterministic.
2. Every ID in `evidence` and `rationale` exists in the supplied Macula file.
3. Answer positions are balanced over the whole set; the app shuffles with a seeded shuffle.
4. Length tell: the correct option is not the longest by more than 25% or 12 characters.
5. No Hebrew/Greek characters in stems, options or feedback.
6. Cross items: every unit in `requires` has been read, and the link used is marked checked in `meta.html`.
7. By hand, on a sample: the user reads the ESV and confirms the correct answer still holds there. This is a human check; no AI may be given the ESV text.

## Scheduling (app side, not the generator)
Order offered: current-unit items, then due repeat items (Leitner box), then cross items whose `requires` are met, up to the time budget. Cap cross items at about 20% of those offered. Statistics are tagged by `type` and `origin`.
