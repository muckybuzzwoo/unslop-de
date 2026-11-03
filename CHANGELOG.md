# Changelog

## 1.0.0 (2026-11-03)

First public release on GitHub.

Added
- New section "Anrede und Form beibehalten": Du/Sie comes from the source text and stays consistent. Mixed source: the more frequent form wins, listed in the change list. Unclear: ask once.
- Gender form of the source text is kept, never added or removed.
- Rule for bad news in Kundenkommunikation: one apology, then what happened, what we do, by when.
- New register Werbetext (website, Über uns, landing page, social post, newsletter).
- Non-German input: the skill says it is built for German and asks before translating.
- Schutzregel 3 removes chatbot tracking leftovers like `utm_source=chatgpt.com` from URLs.
- Tests: four slop texts, expected results, results of two blind runs (run 2: 30 of 33 checks passed, 0 failed).
- README, MIT license, German slide deck in `docs/`.

Changed
- Missing evidence is marked only in the change list, never inline in the text (no "[Beleg fehlt]" brackets). Not re-tested yet.
- LinkedIn under Bewerbung narrowed to profile texts.
- Self-check item 3 also checks Anrede and gender form. Pattern 9 names "zusammenfassend" and "insgesamt".
- muster.md: summary openers and the Wikipedia note on gender signs added.

Fixed
- muster.md: removed a confusing note on "nutzte"/"verwendete" from the stiff-synonym list.

## Before 1.0.0 (2026-08-19)

- Skill built locally and installed as `~/.claude/skills/unslop-de/`, set to `user-invocable-only`. Not published.
