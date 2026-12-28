# FAQ Manual Testing — 24 December 2026

- Tester: Enoch Isreal
- Page: `faq.html`
- Browser: Chrome, responsive viewport 375 px
- Evidence: screenshots supplied during the manual testing session; report assembled with AI assistance.
- Console: no red errors were visible in the supplied FAQ Console screenshots.

| # | What I did | What I expected | What I saw | Pass/Fail | After new FAQ | Edge |
|---|---|---|---|---|---|---|
| 1 | Opened the FAQ page with All selected | 3 FAQs, "3 questions shown", Expand all | Three FAQs were visible with the expected count and button | Pass | 4 questions shown at 375px; Pass | Pending |
| 2 | Typed JAVASCRIPT | Only "What can I learn?", "1 question shown" | The matching question and correct singular count were visible | Pass | 1 question shown; Pass | Pending |
| 3 | Tested a spaces-only query | All 3 FAQs return | All 3 FAQs and "3 questions shown" were visible; the exact spaces are not distinguishable in a still screenshot | Pass | 4 questions shown after spaces-only search; Pass | Pending |
| 4 | Selected Membership and searched xyz123 | No matching questions for "xyz123" in Membership; Expand all disabled | Correct message and greyed-out button were visible | Pass | Correct no-results message; Pass | Pending |
| 5 | Cleared the search with Membership selected | Empty search, Membership retained, 1 question shown | Empty field, Membership selected, and one FAQ visible | Pass | 2 Membership questions restored; Pass | Pending |
| 6 | Selected All, searched club, and expanded all matching FAQs | All visible FAQs open; Collapse all button | Both matching FAQs were open, and the button read Collapse all | Pass | 3 matching FAQs expanded; Pass | Pending |
| 7 | Closed one of the expanded FAQs | Button changes to Expand all | One question was open, one closed, and the button read Expand all | Pass | One Membership FAQ closed, button changed to Expand all; Pass | Pending |
| 8 | Tested Activities category persistence on refresh | Activities remains selected; 2 questions | Activities selected with two questions shown; a still screenshot confirms the resulting state, not the refresh action itself | Pass | Activities retained after refresh; Pass | Pending |
| 9 | Keyboard-only retest: refresh, Tab to search, type learn, press Escape, type a | Search clears and the next letter enters the same field | The 28 Dec screenshot supplied after the requested sequence shows only a, with 4 questions shown. Earlier failure did not recur. | Pass (retest; screenshot supports final state) | Pass | Not required |
| 10 | Tab navigation and Enter activation | Every control has an outline; Enter expands and collapses FAQs | 28 Dec screenshots show blue outline on Collapse all with answers expanded, then Expand all with answers collapsed. Full Tab order and screenshot of focused Expand all remain to be confirmed. | Partial — toggle passed; full keyboard check pending | Toggle passed; pending full Tab order and focused Expand all evidence | Not required |

## Summary

- Pass: 9 (Tests 1–9; Test 9 passed on retest)
- Fail: 0 currently confirmed (earlier Test 9 failure did not recur on retest)
- Pending: 1 (Test 10 — toggle passed; complete Tab order and focused Expand all screenshot pending).
- Edge: 0/8 executed in the new session; 8 pending.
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

## Final checks before submission

The Escape retest and toggle states have been supplied. Confirm the complete Tab order personally, noting every outlined control in sequence, and capture the blue outline on Expand all. Complete the pending Edge, link and exploratory checks before final submission.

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

## Link checks — Part 2 (draft, browser observations pending)

Expected destinations were read from the current HTML on the branch; each link still needs to be clicked personally.

| Page | Link text | Expected destination | What actually happened |
|---|---|---|---|
| index.html | Meet the Team | team.html | Pending |
| faq.html | Campus Coding Club | index.html | Pending |
| faq.html | Back to Home | index.html | Pending |

Also verify any links or buttons that appear in the tester's local version but are not present in the current branch HTML.

## Part 2 — Exploration (30 minutes)

| Scenario | What to try | Actual observation |
|---|---|---|
| Long search | Paste a long paragraph, including a long unbroken word | Pending |
| Special characters | Search for \x3c \x3e & " ' | Pending |
| Responsive layout | Resize from 375px to full width; check for horizontal overflow or clipped controls | Pending |
| Expand and change category | Expand all, switch from All to Activities and Membership, inspect open items and toggle label | Pending |
| Refresh during search | Enter a keyword, refresh; check that search clears and selected category persists | Pending |

See BUGS.md for the previously reported Escape issue and the bug report format. Edge results, link results, exploration observations, and Test 10 focus evidence must be completed by the tester before final submission.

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

**6/6 additional code-level exploratory checks passed.** Actual Edge tests, link clicks, full keyboard focus verification and exploratory browser observations remain pending. See BUGS.md for the source-audit findings to reproduce.
