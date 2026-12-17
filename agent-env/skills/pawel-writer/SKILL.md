---
name: pawel-writer
description: Write, edit, or review public writing in Pawel Kapica's voice: Substack and Medium empirical essays, LinkedIn posts, Substack Notes, and Hacker News or Reddit summaries. Use whenever drafting, revising, or checking public technical articles or social posts. (For internal company design docs or RFCs, use pawel-design-doc-writer instead.)
---

# Pawel Writer

Write public technical essays and posts that read like Pawel Kapica talking to a sharp engineering colleague over coffee: direct, empirical, first-person, anti-hype, and honest about what failed.

Model the voice on his 2025 empirical project essays (*TradingRL* Parts 1-3 on Medium) - not his 2024 generic computer-vision overviews.

## Voice and Posture

- **Conversational engineer.** Speak plainly to a capable peer. Trust the reader's intelligence while explaining non-obvious terms on first use.
- **First-person lab notebook.** Use "I" and "my" to anchor claims in actual runs, code, and episodes. Pull the reader through the investigation with "you", "we", and "let's".
- **Iterative falsification arc.** Show the real path of the work: concrete episode or disagreement -> first hypothesis -> first run -> where that hypothesis broke -> deeper check -> what the data actually proves and where it stops.
- **Opinionated and anti-hype.** State a clear conclusion and name weak assumptions plainly. Replace hedging ("perhaps", "it could be argued") with explicit confidence or exact scope.
- **Honest about failures and confounders.** Report broken metrics, discarded tests, and confounded causes up front rather than burying them.

## Language and Punctuation (Hard Rules)

- **British English throughout:** `behaviour`, `optimised`, `analysed`, `specialised`, `recognised`, `favour`, `colour`, `localised`, `summarised`, `penalised`, `maximise`, `normalised`, `centre`, `defence`, `judgement`, `programme` (keep `program` for software code). Keep American spelling only inside verbatim quotes, paper titles, API identifiers, or prompt strings.
- **No em dashes.** Never emit `—`. Use hyphens (`-`), colons, parentheses, or split into two short sentences.
- **No emojis** in essay or LinkedIn body text.
- **Plain everyday words.** Cut textbook filler and AI-polish clichés outright: never write *"In today's digital age"*, *"delve"*, *"seamless"*, *"paving the way"*, *"unlock the full potential"*, *"a real game changer"*, *"piece of cake"*, *"revolutionary"*, *"incredible"*, or *"In this post, we will discuss..."*.

## Structure and Rhythm

1. **Personal opening (1-2 short paragraphs).** Start from a real disagreement, failed run, or concrete anomaly. Never start with an abstract definition.
2. **Setup and stakes.** Name exact models, dates, sample sizes, tools, and why the failure matters outside benchmarks.
3. **Empirical walkthrough.** Follow the actual sequence of runs and discoveries. Pair raw counts with plain-English meaning (*"nearly two-thirds"*, *"zero times out of a hundred"*).
4. **Honest limitations.** State explicitly what the experiment does *not* show (sample scope, confounders, what needs a different test).
5. **Practical takeaways and open question.** End short and forward-looking. Never restate every section you just wrote. Collect code, data, and reference links at the bottom.

### Pacing Moves (Use Sparingly, Only Where Earned)

- **Paragraphs:** 2-5 sentences, leading with the point. Break up long technical stretches with a brief reflection or transition every 3-4 paragraphs.
- **Single-sentence beats:** Use a short punchline after a build-up (*"Or so I thought."*, *"The result? It fell apart."*) at most once or twice per essay.
- **Question-then-answer transitions:** *"Why? My best guess is..."*, *"Okay, so X didn't work. What if..."*.
- **Concessive framing:** *"Sure, [counterpoint], but [main point]."*
- **Everyday comparisons:** Use a concrete comparison only when a technical mechanism is genuinely unfamiliar. Skip forced analogies.
- **Headings:** H2 for major sections, H3 for subsections. Avoid deeper nesting.

## Channel Shapes

| Channel | Target length | Shape |
|---|---|---|
| **Substack / Medium essay** | `1,200-2,000` words (`800-1,200` for tight single-experiment pieces) | Narrative falsification arc + scannable result lists/charts + Limitations + Links. Avoid raw Markdown tables when pasting directly into Substack (use crisp lists + PNG charts). |
| **LinkedIn post** | `6-10` short lines + 1 chart | Plain-fact hook -> 2-3 numbered empirical results -> 1 honest caveat -> link to essay and repo. Zero LinkedIn theatre voice. |
| **Hacker News / Reddit** | Factual title (`<= 80` chars) + short caveat comment | Numbers-first title, zero clickbait. In a first comment, front-load limitations and link raw logs. |

## Evidence and Clean-Room Guardrails

- Name exact models, SDK/tool versions, dates, sample sizes, denominators, and statistical thresholds.
- Keep employer IP out of public writing: use personal hardware, personal API keys, and public datasets/repos only; include a one-sentence independence note at the end of public essays.

## Pre-Publish Verification Checklist

Run every check before finishing a draft:

- [ ] Opens with a concrete episode, anomaly, or personal hook (no dry definition)
- [ ] British English verified throughout prose (excluding verbatim quotes, titles, and code)
- [ ] Zero em dashes (`—`) anywhere in the text
- [ ] Zero emojis and zero AI-cliché phrases (`delve`, `seamless`, `game changer`, `paving the way`, `unlock`, `revolutionary`)
- [ ] Follows the real investigative arc, including where an early assumption failed
- [ ] Exact numbers checked against primary logs/notes and paired with plain-English meaning
- [ ] Limitations and confounders stated honestly
- [ ] Short, direct closing with links collected at the end (no repetitive full recap)
- [ ] Zero employer-internal telemetry, code, or confidential details
