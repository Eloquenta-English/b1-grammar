# B1 Grammar Lessons — Full Topic Plan

## Goal
Rebuild the B1 grammar section as original, self-contained HTML lessons with:
- Explanation + 3 exercises per lesson
- Shared hue/glow theme slider
- localStorage progress
- Randomised lesson order

## File naming pattern
`lesson-NN-slug.html`

## Proposed original lesson order (randomised, not copied from source)

1. **Lesson 01** — Present Simple vs Present Continuous  *(built)*
2. **Lesson 02** — Talking About the Future: Will, Going to, Present Continuous
3. **Lesson 03** — Articles: A, An, The, or No Article
4. **Lesson 04** — Past Simple vs Present Perfect
5. **Lesson 05** — Modal Verbs: Can, Could, Be Able To
6. **Lesson 06** — Reflexive Pronouns: Myself, Yourself, Ourselves
7. **Lesson 07** — Past Tenses: Simple, Continuous, Perfect
8. **Lesson 08** — Giving Advice: Have to, Must, Should
9. **Lesson 09** — -Ed and -ing Adjectives
10. **Lesson 10** — Time Words: During, For, While
11. **Lesson 11** — Another, Other, The Other
12. **Lesson 12** — Used to, Be Used to, Get Used to
13. **Lesson 13** — Passive Voice: Be + Past Participle
14. **Lesson 14** — Active vs Passive Voice
15. **Lesson 15** — Modal Verbs of Deduction: Must, Might, Can't
16. **Lesson 16** — Present Perfect Simple vs Continuous
17. **Lesson 17** — Comparative and Superlative Adjectives
18. **Lesson 18** — B1 Verb Tense Review

## Lesson page structure (same every time)
- Header + back link + theme slider
- Progress dots
- Tabs: Explanation / Exercise 1 / Exercise 2 / Exercise 3
- Explanation: original intro + form chart + use cards + image placeholder
- Exercise 1: multiple choice dropdowns
- Exercise 2: classify or short answer
- Exercise 3: correct the mistake / fill blanks
- Check Answers buttons with score boxes
- Finish Lesson button saves completion to localStorage

## Style rules
- `--hue` and `--glow` CSS variables
- Background `hsl(var(--hue), 18%, 8%)`
- Two fixed grammar colours per lesson (e.g. blue/red for simple/continuous)
- Theme dot changes with hue slider
- Mobile-first, single-column below 720px

## Next step
Build Lesson 2 (Future forms) next when you say go.
