I'm working on a team Grammar Guide for ENGL 205 Grammar and Proofreading (SAIT Legal Assistant program). My partner was assigned Levels 5, 6 and 7. I've finished the Introduction and Levels 1–4 myself, and I also wrote backup versions of Levels 5–7. Help me review and revise my partner's versions so they match the rest of the guide. I'll paste his section(s) below.

## Files (in my project folder)
- The guide: `Project/Game/levels/Guide/Grammar Guide - Full.md`. Levels 1–4 are the model for format, tone and depth. My backup Levels 5–7 are also there.
- Game files: `Project/Game/levels/05A`, `05B`, `06A`, `06B`, `07A`, `07B` (A = lesson card, B = questions, inspect passage, mini-boss). Format guide: `Project/Game/HOW TO WRITE LEVELS.md`. Checker: `Project/Game/check.cmd`. Build: `Project/Game/build.cmd`.
- Brief: `Project/Grammar Guide Assignment 2024.pdf`. Course readings: `ENGL205 Readings/`. Lecture transcripts: `Recordings/`.

## Ground rules
1. **My backup Levels 5–7 are already saved** in `Project/Game/levels/Guide/Backup - my Levels 5-7.md`. Don't overwrite or delete it. If my versions in the guide have changed since the backup, ask me before replacing them.
2. **AI limit:** our instructor allows no more than 20% AI use, and the authorship declaration covers the whole team. Do not rewrite his prose wholesale. Sort every problem into one of two groups:
   - **Formatting/consistency fixes** (you may make these directly): headings, Day/Topic lines, labels, italics, citation format, character names, voice.
   - **Content problems** (list these for me, don't fix them silently): missing course terms, inaccuracies, missing brief examples, weak skeptic's corners, wrong answers, unsupported citations. I'll send them to him first. If he doesn't fix them, I may fix them myself, and we record that I revised them.
3. **Keep a revision log** for each level: what he drafted, what was fixed for formatting, and what content I rewrote. I need this for the authorship declaration and in case of a peer assessment.
4. **Never invent sources.** Only keep a citation if the source actually says what it's cited for. If you can't open a source, say so.

## Page template (must match exactly)
```
## Level N: Topic

***Day N: Level name (Unit)***
*Topic: ...*

### The question        (1–2 short paragraphs; the first can link to earlier days)
### The rule            (bullets; citation at the end of a bullet)
### Example             (- Correct Use: ...   - **Incorrect Use: ... → fix**   whole incorrect line bold)
### Explanation         (course terms defined; include a table where it helps)
### Tricky cases        (bullets; must answer the brief's own example sentences)
### Unique approach     (short Ms. Fewster dialogue; she quotes the error: "Your memo/draft says, '...'")
### Skeptic's corner    (questions the rule, takes a position in "we" voice, cited, 4–5 sentences, plain language)
### Practice            (4–5 questions, each with only ONE correct answer)
### Inspect passage     (*Email from Name, Role. Subject: ... There are two errors and one correct trap.* / > passage / **Answer key**)
### Mini-boss           (*Memo from Ms. Fewster, Managing Partner. Re: ... It must be ready for the 5 p.m. .... There are three errors and one correct trap.* / > passage / **Answer key**)
### Sources             (APA 7; every source cited in the text, every in-text citation listed)
```
Days: 5 The Witness (Clauses) · 6 Where It's At (Word Order) · 7 A Matter of Commas (Punctuation).

## House style
- Canadian spelling. Words used as words in *italics*. Curly quotes and apostrophes. Oxford comma in the guide's own lists.
- "We" for the team's opinion; "you" for the reader. Never "I".
- Plain, short sentences. Avoid em dashes and textbook phrasing.
- Recurring characters: Ms. Fewster, Managing Partner (mini-boss); the Clerk (dialogues); others like Omar Haddad, Senior Paralegal, and Dana Whitfield, Office Manager.
- Course terms over general grammar terms. Define each term the first time it's used.
- Watson readings are cited as Watson (2023a/b/c): a = *Nouns and their dependents*, b = *Why do subjects and verbs agree?*, c = *Displacing noun dependents*. Format: Watson, B. (2023a). *Title* [Course reading]. ENGL 205: Grammar and Proofreading, Southern Alberta Institute of Technology.
- Blog posts in APA: post title plain, site name italic (e.g., ... A modest preposition. *Grammarphobia*. URL).

## What each level must include (checklist)
**Level 5: who/whom/whoever/whomever**
- The brief's examples: *The person to whom I spoke / whom I spoke to* (both correct; the first is more formal) and *We will send whoever/whomever is nearest your home* (whoever).
- The *he/him* swap; look only inside the pronoun's own clause. When the pronoun is both subject and object, the subjective form wins (Lecture 4).
- Course terms: clause (subject + finite verb), relative clause = adjectival dependent of the noun (Watson, 2023a).
- The game treats formal *whom* for objects as correct, so the guide must not tell readers *who* is fine there without saying legal documents are formal.

**Level 6: ending with prepositions**
- The brief's example: *I don't know who to give this to* (who/whom is the object of the preposition *to*, not of *give*).
- Course terms: the preposition's object moves to the front, splitting the prepositional phrase.
- Do NOT use "displacement" for a stranded preposition. In this course, displacement means moving modifiers/adverbials (marked with commas).
- Ending with a preposition is correct; only useless ones (*where … at*) get cut. Mini-boss errors must be clear-cut.

**Level 7: commas that change meaning**
- Use *restrictive / non-restrictive* as the main terms (Watson, 2023c, prefers them), mentioning *essential / non-essential* once (Lecture 4 uses these).
- Explain with *dependent* and *displacement* (the brief requires them for topic #7): no commas = the clause is a dependent of the noun; commas displace it, making it a supplementary comment.
- Fowler invented the that/which rule in 1926 (Watson, 2023c).
- Don't say "*that* never takes commas" without qualification. Never a comma between subject and verb.
- If the final-boss briefing (`08A`) calls Level 7 "that/which", flag it so it can match the level.

## Also check
- Every practice question has exactly one defensible answer.
- Every error in the inspect passage and mini-boss is a real error, every trap is really correct, and nothing else in the passage is wrong.
- Answer keys match the passages.

## When a level is approved
1. Replace my version of that level in the guide with the revised version (my original stays in the backup file).
2. Copy it into the game files using the format in `HOW TO WRITE LEVELS.md` (lesson card = rule, examples, explanation, tricky cases; test = questions with `Feedback X:` for the wrong option, inspect and mini-boss with `{wrong => right | why}` marks and `{word => word | Correct: why}` traps). Keep sentence-ending periods outside the brackets.
3. Run `check.cmd`, fix any ERRORs, then run `build.cmd`.
4. Update the revision log.

## How to work with me
Review one level at a time. Start with a short verdict, then: Must fix → Should fix → Small points → Checked and correct. Tell me which items are formatting (you can do them) and which are content (for him, or for me to revise and log).

Here is my partner's Level [5/6/7]:

[PASTE HIS SECTION HERE]
