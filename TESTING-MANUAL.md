# FAQ Manual Testing — 24 December 2026

- Tester: Enoch Isreal
- Page: `faq.html`
- Browser: Chrome, responsive viewport 375 px
- Evidence: screenshots supplied during the manual testing session; report assembled with AI assistance.
- Console: no red errors were visible in the supplied FAQ Console screenshots.

| # | What I did | What I expected | What I saw | Pass/Fail | After new FAQ | Edge |
|---|---|---|---|---|---|---|
| 1 | Opened the FAQ page with All selected | 3 FAQs, "3 questions shown", Expand all | Three FAQs were visible with the expected count and button | Pass | 4 questions shown at 375px; Pass | Pass |
| 2 | Typed JAVASCRIPT | Only "What can I learn?", "1 question shown" | The matching question and correct singular count were visible | Pass | 1 question shown; Pass | Pass |
| 3 | Tested a spaces-only query | All 3 FAQs return | All 3 FAQs and "3 questions shown" were visible; the exact spaces are not distinguishable in a still screenshot | Pass | 4 questions shown after spaces-only search; Pass | Pass |
| 4 | Selected Membership and searched xyz123 | No matching questions for "xyz123" in Membership; Expand all disabled | Correct message and greyed-out button were visible | Pass | Correct no-results message; Pass | Pass |
| 5 | Cleared the search with Membership selected | Empty search, Membership retained, 1 question shown | Empty field, Membership selected, and one FAQ visible | Pass | 2 Membership questions restored; Pass | Pass |
| 6 | Selected All, searched club, and expanded all matching FAQs | All visible FAQs open; Collapse all button | Both matching FAQs were open, and the button read Collapse all | Pass | 3 matching FAQs expanded; Pass | Pass |
| 7 | Closed one of the expanded FAQs | Button changes to Expand all | One question was open, one closed, and the button read Expand all | Pass | One Membership FAQ closed, button changed to Expand all; Pass | Pass |
| 8 | Tested Activities category persistence on refresh | Activities remains selected; 2 questions | Activities selected with two questions shown; a still screenshot confirms the resulting state, not the refresh action itself | Pass | Activities retained after refresh; Pass | Pass |
| 9 | Keyboard-only retest: refresh, Tab to search, type learn, press Escape, type a | Search clears and the next letter enters the same field | The 28 Dec screenshot supplied after the requested sequence shows only a, with 4 questions shown. Earlier failure did not recur. | Pass (retest; screenshot supports final state) | Pass | Not required |
| 10 | Tab navigation and Enter activation | Every control has an outline; Enter expands and collapses FAQs | 28 Dec Chrome screenshots show blue outline on Collapse all with answers expanded, then Expand all with answers collapsed. On 29 Dec, Edge screenshots also show blue outlines on Search FAQs and Clear Search, and expanded/collapsed states for all four FAQs. Full keyboard order and focused Expand all evidence remain unverified. | Partial — toggle passed; full keyboard check pending | Toggle passed; pending full Tab order and focused Expand all evidence | Not required |

## Summary

- Pass: 9 (Tests 1–9; Test 9 passed on retest)
- Fail: 0 currently confirmed (earlier Test 9 failure did not recur on retest)
- Pending: 1 (Test 10 — toggle passed; complete Tab order and focused Expand all screenshot pending).
- Edge: 8/8 passed (Tests 1–4 on 28 December; Tests 5–8 on 29 December). Test 3 screenshot shows all four results; the spaces themselves are not visible. Test 8 screenshot supports the resulting Activities state; the refresh action itself is not visible in a still image.
- Console: no red FAQ errors visible in the supplied screenshots.

## Screenshots

### 28 December retest evidence (original WebP screenshots)

- [Test 9 — search contains only a](test-screenshots/test-09-escape-retest.webp)
- [Test 10 — expanded state and visible Collapse all focus outline](test-screenshots/test-10-enter-expanded-focus.webp)
- [Test 10 — collapsed state](test-screenshots/test-10-enter-collapsed.webp)


- [Test 4 — no matches](test-screenshots/test-04-no-matches.png)
- [Test 6 — expanded results](test-screenshots/test-06-expand-all.png)
- [Test 10 — visible search focus](test-screenshots/test-10-keyboard-focus.png)
- [Test 10 — collapsed state](test-screenshots/test-10-toggle-collapsed.png)

The original user screenshots were converted from WebP to PNG without changing the displayed content. The Test 10 screenshots document the observed states but do not alone prove every keyboard action.

### 29 December additional Edge evidence

- [Search FAQs — visible blue focus outline](test-screenshots/test-10-edge-search-focus.webp)
- [Clear Search — visible blue focus outline](test-screenshots/test-10-edge-clear-focus.webp)
- [All four FAQs expanded](test-screenshots/test-10-edge-expanded.webp)
- [All four FAQs collapsed](test-screenshots/test-10-edge-collapsed.webp)

These screenshots confirm individual focus states and toggle outcomes, but do not establish the complete Tab order or whether every toggle was activated with Enter.

## Final checks before submission

The Escape retest and toggle states have been supplied. Confirm the complete Tab order personally, noting every outlined control in sequence, and capture the blue outline on Expand all. Complete exploratory checks before final submission. Edge Tests 1–8 have passed. The local navigation checks passed.

## Regression predictions

| Test | Prediction | Actual result | Status |
|---|---|---|---|
| Page load (All) | 4 questions shown | 4 questions shown at 375px | Pass |
| Membership | 2 questions shown | 2 questions shown | Pass |
| Activities | 2 questions shown | 2 questions shown | Pass |
| Search club with All | 3 questions shown | 3 questions shown | Pass |
| Search free with All | 1 question shown | 1 question shown | Pass |
| Search free with Activities | No matching questions | No matching questions | Pass |
| Expand all with Membership | 2 FAQs open | 2 FAQs open | Pass |

## Logic test result after adding the FAQ

27 / 27 passed in Chrome.
The logic tests use fixed sample text and numeric inputs.
Adding another FAQ does not change the logic functions.

## Link checks — Part 2 (29 December 2026)

Manual navigation on the tester's local Chrome server was performed with screenshot evidence supplied during the session.

| Page | Link text | Expected destination | What actually happened |
|---|---|---|---|
| index.html | Meet the Team | team.html | PASS — Team page opened |
| faq.html | Campus Coding Club | index.html | PASS — Home page opened |
| faq.html | Back to Home | index.html | PASS — Home page opened |
| team.html | Back to Home | index.html | PASS — Home page opened |

All four observed navigation checks passed locally. Local `team.html` is present, although the GitHub branch still returns Not Found for that path. Home appeared unstyled on arrival. See BUGS.md.

Evidence: [Team page](test-screenshots/link-home-team.webp) and [FAQ Back to Home result](test-screenshots/link-faq-back-home.webp).

## Part 2 — Exploration (30 minutes)

| Scenario | What to try | Actual observation |
|---|---|---|
| Long search | Paste a long paragraph, including a long unbroken word | Pending |
| Special characters | Search for \x3c \x3e & " ' | Pending |
| Responsive layout | Resize from 375px to full width; check for horizontal overflow or clipped controls | Pending |
| Expand and change category | Expand all, switch from All to Activities and Membership, inspect open items and toggle label | Partial — 29 Dec Edge screenshots show Membership with two expanded FAQs, then `club` with Membership (two open FAQs) and All (three open FAQs), with Collapse all displayed. The exact All → Activities → Membership sequence remains pending. |
| Refresh during search | Enter a keyword, refresh; check that search clears and selected category persists | Partial — Edge Test 8 supports Activities persistence and an empty search in the resulting state; refresh with a nonempty query has not been independently confirmed. |

See BUGS.md for the previously reported Escape issue and the bug report format. Remaining exploration scenarios and the full Test 10 keyboard sequence must be completed by the tester before final submission. The 30-minute exploration duration is not verified.

## Additional AI-assisted source audit — 28 December 2026

This audit supplements, but does not replace, the trainer's personal browser checks. It used the current branch's HTML, CSS and JavaScript; no Edge or live UI session was available. All links below were inspected in the sources and target files checked through GitHub, not clicked in a browser.

| Link | Target in HTML | Source audit result |
|---|---|---|
| Home — Meet the Team | team.html | FAIL (repository target not found on this branch; confirm by clicking locally) |
| FAQ — Campus Coding Club | index.html | PASS (target file exists; live navigation not verified) |
| FAQ — Back to Home | index.html | PASS (target file exists; live navigation not verified) |

Expected Tab sequence from source: Campus Coding Club → Search FAQs → Clear Search → Category → Expand all → What activities does the club offer? → What can I learn? → Who is the club for? → Is there a membership fee? → Back to Home. The stylesheet defines a focus-visible outline. This is a source-order check, not a record of the tester observing each outline.

### Exploratory code-level checks

| Scenario | AI-assisted result |
|---|---|
| 5000-character token and long paragraph search | PASS — mock DOM shows no results and disabled Expand all; visual layout not tested |
| Special characters and markup-like text | PASS — no-results message receives literal text via textContent |
| Clear Search after invalid query | PASS — mock focus restored and four questions shown |
| Expand all then select Activities and Membership | PASS — two visible open questions and Collapse all label in each category |
| Refresh with a typed search and saved category | PASS — simulated reload clears search, preserves Membership and restores two questions |
| Invalid saved category | PASS — simulated reload falls back to All |
| Layout at 375px and desktop widths | Pending — visual browser resizing is required |

**6/6 additional code-level exploratory checks passed.** The 29 December manual navigation results above supersede local link-click uncertainty. Full keyboard focus verification and exploratory browser observations remain pending. See BUGS.md for the source-audit findings to reproduce.

## Microsoft Edge — completed 29 December 2026

Local Windows Edge session; results are based on the tester's supplied screenshots after the instructed actions.

| Test | Actual result | Status |
|---|---|---|
| 1 | All selected; 4 questions shown | Pass |
| 2 | JAVASCRIPT; one matching question, What can I learn? | Pass |
| 3 | Four questions returned after the instructed spaces-only search; exact spaces not visible in screenshot | Pass |
| 4 | Membership and xyz123; no matches, disabled Expand all | Pass |
| 5 | Empty field, Membership retained, two questions shown and visible search focus outline | Pass |
| 6 | All selected, club searched, three questions expanded and Collapse all displayed | Pass |
| 7 | One question closed, two stayed open and Expand all displayed | Pass |
| 8 | Activities selected, empty search and two activity questions shown after the instructed refresh; image verifies final state | Pass |

**8/8 passed in Microsoft Edge.** Screenshots were supplied in the testing chat; they document the visual outcomes, not a recording of every input action.
