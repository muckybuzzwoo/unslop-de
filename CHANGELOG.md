# Changelog

## 1.1.0 (2026-12-03)

Added
- Schutzregel 1 now bans new sentences: rewriting may reshape existing sentences, never add one that states an intent, a promise or a transition. Closes the "Dabei wollen wir die Fehler schnell und gründlich beheben" case from run 2.
- Schutzregel 4 now bans upgrading a vague source. "Studien zeigen" must not become "Laut einer Studie"; plural stays plural and a link does not make a claim sourced. Closes the second open case from run 2.
- Self-check items 14 and 15: markings belong in the change list, not in the target text; a vague source must not have become more precise.
- `license: MIT` in the SKILL.md frontmatter (accepted field for claude.ai and the Skills API).
- Table of contents at the top of `references/muster.md`, as the Anthropic best-practices page asks for reference files over 100 lines.

Changed
- `description` rewritten: main use case first, plus the trigger phrases a user actually types ("mach das weniger nach KI", "unslop den Text", "klingt das wie ChatGPT"). 442 characters, limit is 1024.
- Frontmatter `metadata` cut from three prose blocks to one line pointing at README.md. The provenance and portability notes live in README.md and CLAUDE.md, not in the per-call token budget.

- "Anrede und Form beibehalten": if the only Anrede of the text sits in a passage that is about to be cut, the Anrede beats the deletion but not the content. First carry it into a sentence that holds a checkable statement and survives anyway; only if no such sentence exists may it go, and then the Änderungsliste says so. A passage never survives just because it carries the Anrede. Includes a worked example. Self-check item 3 extended to ask whether the Anrede disappeared through a deletion.

Tested
- Blind run 3 (`tests/results-2026-12-03.md`): 32 of 33 checks passed, 1 partial, 0 failed. Run 2 was 30 / 3 / 0. All three run-2 partials are closed.
- Blind run 4, after the first version of the Anrede rule: 32 / 1 / 0 again. 03 check 6 became a pass, but check 3 flipped to partial, because the rewritten sentence kept the empty claim of "den Kunden abholen". That exposed a real conflict between the Werbetext rule and the Anrede rule.
- Blind run 5, after the Anrede rule was turned into an order of operations: **33 of 33 checks passed, 0 partial, 0 failed**, the first clean run. Text 03 satisfies both checks at once: the floskel is gone without a paraphrase, and the Sie lives on in the sentence carrying the facts. Run history: 30 / 3 / 0, then 32 / 1 / 0 twice, then 33 / 0 / 0.
- Four rough edges that no check covers are listed in `tests/results-2026-12-03.md`, the most persistent being the pointless Anrede question in the Sachtext register.
- `.gitignore` now ignores `tests/output*/` instead of listing each run.

Checked against https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices and https://code.claude.com/docs/en/skills on 2026-12-03. SKILL.md is 169 lines, the documented limit is 500.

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
