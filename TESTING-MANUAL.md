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
| 9 | Refreshed FAQ, focused search using Tab, typed learn, pressed Escape | Search empties and the next letter enters the same field | During the later Chrome session, the tester reported Escape did not work; learn remained in the field. Focus retention not confirmed. | Fail (reported; retest needed) | Current branch code-level checks pass; manual retest pending | Not required |
| 10 | Keyboard-only Tab navigation and Enter activation | Every control has an outline; Enter expands then collapses the FAQs | Earlier screenshots show search focus and collapsed state; full Tab order, Enter activation and focused toggle screenshot remain unverified. | Pending | Expected keyboard operation; pending | Not required |

## Summary

- Pass: 8
- Fail: 1 reported (Test 9, later Chrome session; retest pending)
- Pending: 1 (Test 10); Test 9 also needs a retest.
- Edge: 0/8 executed in the new session; 8 pending.
- Console: no red FAQ errors visible in the supplied screenshots.

## Screenshots

- [Test 4 — no matches](test-screenshots/test-04-no-matches.png)
- [Test 6 — expanded results](test-screenshots/test-06-expand-all.png)
- [Test 10 — visible search focus](test-screenshots/test-10-keyboard-focus.png)
- [Test 10 — collapsed state](test-screenshots/test-10-toggle-collapsed.png)

The original user screenshots were converted from WebP to PNG without changing the displayed content. The Test 10 screenshots document the observed states but do not alone prove every keyboard action.

## Final checks before submission

Confirm personally that Escape retains focus in the search box and that Tab gives all four controls a visible outline and Enter activates the toggle. Update the corresponding rows and summary only after those checks pass. Capture the focused toggle if possible and add it to the screenshot folder. Commit and push from your own GitHub account.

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
