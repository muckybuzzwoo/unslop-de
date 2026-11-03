# Changelog

## 2026-11-03 (after test run 2)

- SKILL.md: missing evidence is marked only in the change list, never inline in the text (no "[Beleg fehlt]" brackets). Not re-tested.

## 2026-11-03 (after test run 1)

- SKILL.md: Schutzregel 3 now removes chatbot tracking leftovers like `utm_source=chatgpt.com` from URLs.
- SKILL.md: mixed Du/Sie in the source: the more frequent form wins, listed in the change list.
- SKILL.md: new register Werbetext (website, Über uns, landing page, social post, newsletter). LinkedIn under Bewerbung narrowed to profile texts.
- SKILL.md: non-German input: say the skill is for German, ask before translating.

## 2026-11-03

- Project folder created. `skill/unslop-de/` is now the source of truth.
- SKILL.md: new section "Anrede und Form beibehalten" (Du/Sie consistent, ask if unclear, keep gender form).
- SKILL.md: rule for bad news in Kundenkommunikation (one apology, then what happened, what we do, by when).
- SKILL.md: self-check item 3 also checks Anrede and gender form. Pattern 9 names "zusammenfassend" and "insgesamt".
- muster.md: removed confusing note on "nutzte"/"verwendete" from the stiff-synonym list.
- muster.md: summary openers and the Wikipedia note on gender signs added.

## 2026-08-19

- Skill built and installed globally as `~/.claude/skills/unslop-de/`, set to `user-invocable-only`.
