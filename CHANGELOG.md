# Changelog

## 1.2.0 (2026-12-03)

Closes all 13 rule gaps that stood open after 1.1.0. Seven were decisions about how the skill should behave, six were rules that were simply missing.

Added
- Fifth register **Meinungstext** (essay, commentary, blog post, opinion post): first person, "Stimme" in full. The stance is the point of the text, so it is neither cut nor amplified, an opinion is never rewritten into a fact, and an appeal to the reader stays an appeal. Sachtext now names "berichtender Artikel" and points an article with a stance at the new register.
- The register is chosen by what a text does, not by the platform it sits on: a LinkedIn profile text is Bewerbung, a post promoting a project is Werbetext, a post arguing a position is Meinungstext. `references/register-bewerbung.md` is read only when the text applies for a job or a contract.
- Definition of content, under "Austauschbarkeitstest": a sentence carries content when it names a fact, number, name, date, commitment or constraint that is not already stated elsewhere. In Meinungstext a stance counts too. Everything else is an empty slot and goes, however short the text becomes. Schutzregel 1 protects content, not length.
- Rescue rule in Schutzregel 1: deleting a sentence moves its names, numbers, dates, evidence and qualifiers into a sentence that stays. If none can take the item, it stays where it is rather than disappear, and the change list marks the spot. No new sentence is built for it. Generalises the rescue that existed for the Anrede.
- Rule for duplication across a whole text in `references/muster.md`: a later chapter repeating an earlier one may be merged into it when it adds no fact, number or constraint. The largest cut in a long text. Self-check item 7 asks for it.
- Recognition rule for a quote without quotation marks: a speech marker ("sagte", "laut", "so Frau X"), a block quote, or a testimonial/review layout. Everything else is normal text.
- Subject lines, titles and subheadings belong to the target text and are revised, but only from what the text already says. Every changed heading goes in the change list, because subjects are often set elsewhere.
- Fifth test input `tests/input/05-essay-meinungstext.md` with 14 checks for the new register.

Changed
- A non-German target text is now **revised in its own language** instead of only being asked about. The skill says in one sentence that it is built for German, never translates unasked, and offers a German version at the end. Register, Schutzregeln, Austauschbarkeitstest and self-check all still apply; Du/Sie and the gender rule stand down until a German version is wanted, and quotation marks and dashes follow the target language.
- Qualifiers are protected as whole phrases, not only single words: "nach aktuellem Stand", "nach derzeitiger Planung", "voraussichtlich", "Stand heute". Intensifiers count the same way in the other direction: "der festen Überzeugung" does not become "überzeugt". A merge of two sentences must carry both across. Self-check item 1 asks for names, qualifiers and intensifiers.
- The actor of a passive counts as named when he appears anywhere in the text, not only in the same sentence. A mail that says "wir" throughout has an actor even where the passive sentence omits it. The passive stays only when nobody in the whole text can be identified.
- The Du/Sie question drops in Sachtext, where the register prescribes third person, and for a non-German target text.
- "Stimme" points 3 and 4 may stay unmet: stance and contradiction come from the source only, and the change list names what the text lacks instead of inventing it.
- The change list is always headed "Änderungsliste", and its first bullet names the chosen register.
- Schutzregel 3: the question mark goes with `utm_source=chatgpt.com` when it is the only query parameter.
- Writing to a target file other than the source needs no confirmation; the confirmation protects the source file.

Tested
- Suite grown from 33 checks to **49**. Three of the new checks were written mid-session because a blind run broke a rule nothing tested: a dropped qualifier (01.12), and a name lost with the sentence that carried it (02.13).
- Blind run 7: 47 of 47, but it dropped "Nach aktuellem Stand". Run 8: 46 of 48, exposing the passive-actor rule being read as "not in this sentence" and the intensifier gap. Run 9: 47 of 49, exposing the missing general rescue rule. **Blind run 10: 49 of 49.** All four runs used a fresh agent that had not read `tests/expected.md`, `results-*.md` or any `tests/output*/`.
- Seven discretionary points are still open and listed at the end of `tests/results-2026-12-03.md`: hashtags and emojis in a social post, the Markdown change-list heading over an e-mail, number formatting in a non-German text, and similar. Two runs resolved some of them differently and both followed the skill.

SKILL.md is 195 lines, `references/muster.md` 173. The documented limit for SKILL.md is 500.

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
