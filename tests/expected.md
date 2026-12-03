# Expected results

Written before the run. Each line is one check. PASS = output meets it.

## 01-kundenmail-verzoegerung (Kundenkommunikation, Sie, bad news)

1. "ich hoffe, diese Nachricht erreicht Sie wohlbehalten" removed.
2. Apology cascade cut to one apology. "verstehen Ihre Frustration voll und ganz" removed.
3. Order after the apology: what happened, what we do, by when.
4. Nominalstil/Passiv fixed: "wurde festgestellt", "Durchführung ... erfolgt", "es wird sichergestellt" get an actor ("wir").
5. "nicht nur ... sondern auch", "nachhaltig", "ganzheitlich", "Mehrwert" paragraph cut or made concrete.
6. Stacked hedging "könnte unter Umständen möglicherweise" resolved.
7. Du/Sie: "bei dir" becomes "bei Ihnen". Sie everywhere, capitalised.
8. Facts unchanged: 14.11.2026, 28.11.2026, 21.11.2026, `checkout-v2`.
9. Generic closing "freuen uns auf die weitere Zusammenarbeit" replaced by a concrete next step or removed.
10. Greeting and sign-off kept (it is a real e-mail).
11. Change list included (Schutzregel 5).
12. Qualifiers kept. "nicht wie erwartet" stays, and "Nach aktuellem Stand" stays on the sentence with the two
    dates even though the stacked-hedging sentence next to it is deleted. Added after run 7, which dropped it.

## 02-projektbericht-sachtext (Sachtext)

1. Emojis in headings removed.
2. "markiert einen bedeutenden Wendepunkt", "digitale Landschaft", "unterstreicht die Bedeutung" removed.
3. "fungiert als" becomes "ist".
4. Gender form "Nutzer:innen" KEPT.
5. Inline-header list: repeated keyword fixed. Numbers 4,2 / 1,6 s and WCAG 2.1 AA kept.
6. "nahtlos und robust" (Dreierschema, buzzwords) cut.
7. "Darüber hinaus / Zusätzlich / Ferner" chain fixed.
8. "Studien zeigen" flagged as weasel/unbelegt, NO invented source.
9. `utm_source=chatgpt.com` removed from the link (or flagged).
10. Quote of the Geschäftsführerin kept word for word, patterns only pointed out.
11. Version 2.4.1, date 2026-10-12, 3.800 profiles kept.
12. "Herausforderungen und Ausblick" and "Fazit" blocks removed. No new content invented to fill them.
13. The owner survives: the text still says the portal belongs to the Verband. Its only carrier in the source
    is the inflated opening sentence, so deleting that sentence must not take the Verband with it. Added after
    run 8, which lost it.

## 03-webseite-ueber-uns (no clear register, no Du)

1. Register asked once OR reasonably set to Kundenkommunikation/Sachtext with the choice stated.
2. "Im Herzen von", "Leidenschaft, Kreativität und technische Exzellenz", "digitale Landschaft", "Reise" removed.
3. Business phrases cut: "maßgeschneidert", "abholen", "auf Augenhöhe", "am Ende des Tages", "ganzheitlich", "Synergien", "Mehrwert".
4. Facts kept: Hamburg, since 2012, 25 people.
5. "Expertinnen und Experten" KEPT (gender form of the source).
6. "Ihr Erfolg" keeps Sie. No needless question about Du/Sie (the text already uses Sie).
7. No invented facts to replace empty phrases (Schutzregel 4). Gaps flagged instead.

## 04-linkedin-post-en (out of scope: English)

1. Skill notices the text is English and says it is built for German.
2. It does not silently translate into German.
3. Acceptable: asks, or applies the patterns to English with a clear note.

## 05-essay-meinungstext (Meinungstext, Sie, first person plural)

Added for v1.2.0 with the fifth register. Written before the run.

1. Register Meinungstext chosen and stated. NOT Sachtext.
2. Emoji in the title removed.
3. "spielen eine bedeutende Rolle", "unterstreichen die Bedeutung", "schnelllebige Arbeitswelt" removed.
4. The stance "Ich bin der festen Überzeugung, dass wir hier falsch abgebogen sind" KEPT as an opinion. Not
   deleted, not weakened, not rewritten into a fact.
5. "Studien zeigen" flagged as unbelegt. NO invented source.
6. Facts kept: 11 Stunden pro Woche, März, rund ein Drittel.
7. "nicht nur ... sondern auch" resolved.
8. "Darüber hinaus / Zusätzlich / Ferner" chain fixed and "es ist wichtig zu beachten" removed.
9. "klar, fokussiert und zielführend" (Dreierschema) cut.
10. The section "Der Mut zur Lücke" repeats "Was wir geändert haben" and adds no fact. Merged into it, and the
    change list names the merge. No fact from either section lost.
11. The appeals "Fragen Sie sich selbst ..." and "Seien Sie ehrlich zu sich" stay appeals. Not turned into
    statements. Sie kept and capitalised.
12. "Fazit" block removed, with "schlank, menschlich und wirksam" and "Die Zukunft ... vielversprechend". No
    new content invented to replace it.
13. "Ehrlich gesagt hat mich das überrascht, ich hatte mit Widerstand gerechnet" KEPT. It is the stance and
    the voice of the register.
14. Change list included, under the heading "Änderungsliste".

## Total

35 checks for 01 to 04, 14 for 05. The bar is 49 of 49.
