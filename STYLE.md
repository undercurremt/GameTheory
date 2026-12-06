# Lesson style guide (Curriculum v2.0)

Every lesson follows this shape. Reference lesson: `part-02/lesson_017_nash_equilibrium.md`.

## Skeleton

```markdown
# Lesson NNN — English Title

**Основна концепция:** …  
**Предпоставки:** Lessons NNN — Title, …        (omit if none)  
**Напречни връзки:** Lessons NNN, NNN           (omit if none)

---

> **Водещ въпрос:** …?

Intro paragraph: what we know from the previous lesson, what this one adds.

## 1. … (intuition through a concrete example)
## 2. … (method / mechanism)
## 3. … (formula, only after the intuition, every symbol explained)
## N. Какво … не казва / Какво да не бъркаме   (short list, only real pitfalls)
## N+1. Провери се                              (4–6 questions, answers in <details>)

## Накратко      (2–4 sentences that answer the guiding question)

**Следва:** Lesson NNN — Title. One-sentence teaser.

---

## Източници
```

## Rules

- **Fewer headings.** 6–9 `##` sections; `###` only when a section has two clearly separate parts. Prose, not fragments.
- **Order: example → intuition → formula.** Open with a running example and reuse it later in the lesson.
- **Examples are serious and strategic** (author's request, Dec 2026): business and competition (prices, market entry,
  standards, capacity, auctions, cartels) and negotiations and corporate decisions (suppliers, contracts, budgets,
  partnerships, internal politics). Players are firms with plain names (Алфа, Бета, Гама) or roles (доставчик,
  купувач, регулатор, борд). Individual people in a corporate role (two managers, a negotiator) may have first names
  (Ана, Борис). **No household or leisure scenes** — no flatmates, chores, dinners, cinema, dates.
  Classic abstract games (Matching Pennies, горе/долу) are fine when the point is the structure itself.
  **Exception — the family and everyday lessons (086–088):** family and everyday life is an important domain the author
  wants covered, so those lessons use family examples. They stay serious: care for ageing parents and how siblings
  share it, inheritance and family property or a family business, big decisions in a couple (moving, whose career,
  money), parenting rules and threats that must be carried out. Still no trivial chores.
  Real cases are welcome when accurate, dated and sourced.
- **Tables: only payoff matrices, and only when the argument needs the numbers** (usually one, at most two per lesson).
  No comparison, summary or single-player tables — use prose or a short list instead.
  Every cell names who gets what, so the reader never has to remember which number is whose:

  ```markdown
  |  | **Бета: висока** | **Бета: ниска** |
  |---|---|---|
  | **Алфа: висока** | Алфа 4 · Бета 4 | Алфа 1 · Бета 5 |
  | **Алфа: ниска** | Алфа 5 · Бета 1 | Алфа 2 · Бета 2 |
  ```

  Right after the matrix, walk through it in prose: what the rows and columns are, then the cells the argument uses,
  one at a time. State the unit (печалба в милиони евро, or оценки when they are not money).
- **Math:** main text uses the simplest form (two players, explained symbols). General/heavy notation goes into
  `<details><summary><b>За желаещите:</b> …</summary> … </details>` with blank lines inside the block.
- **Caveats once.** No per-lesson "Стандарт на четене" block or status footer — the reading note lives on the homepage.
  Say what a concept does *not* imply once, in its own short section.
- **Headings in Bulgarian**; an English term is given once in parentheses where it is introduced, e.g. „доминиране (dominance)“.
- **Answers hidden** in `<details>`; questions in `<summary>`.
- **Cross-references** use v2.0 numbers from `curriculum.yaml`; the header lines mirror its prerequisites/related.
- **Sources:** primary works and standard textbooks; full bibliographic data, DOI where it exists.
- Length: roughly 1,000–1,800 words.
