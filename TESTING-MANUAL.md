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
| 10 | Tab navigation and Enter activation | Every control has an outline; Enter expands and collapses FAQs | 28 Dec Chrome screenshots show blue outline on Collapse all with answers expanded, then Expand all with answers collapsed. On 29 Dec, Edge screenshots also show a blue outline on Search FAQs and expanded/collapsed states for all four FAQs. The previously linked Clear Search file shows the testing chat and is not accepted as direct browser evidence. 29 Dec Chrome screenshots additionally show Collapse all focused, four collapsed FAQs, and Back to Home focused. Full keyboard order and focused Expand all evidence remain unverified. | Partial — toggle passed; full keyboard check pending | Toggle passed; pending full Tab order and focused Expand all evidence | Not required |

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
- Clear Search focus: the previously linked file shows the testing chat rather than a full browser capture; excluded as direct evidence. A replacement browser screenshot is needed if this focus state is required.
- [All four FAQs expanded](test-screenshots/test-10-edge-expanded.webp)
- [All four FAQs collapsed](test-screenshots/test-10-edge-collapsed.webp)

These screenshots confirm individual focus states and toggle outcomes, but do not establish the complete Tab order or whether every toggle was activated with Enter.

### 29 December additional Chrome evidence

- [Collapse all focused, answers expanded](test-screenshots/test-10-chrome-collapse-focus.webp)
- [All four answers collapsed](test-screenshots/test-10-chrome-collapsed.webp)
- [Back to Home focus outline](test-screenshots/test-10-chrome-home-focus.webp)

The screenshots show these states; they do not prove the full Tab/Enter input sequence. The header link has a white focus outline by design, while other controls use blue.

## Final checks before submission

The Escape retest and toggle states have been supplied. The 29 December exploration evidence confirms Bug 03 (mobile overflow). Remaining personal checks: complete Tab order (including focus on Expand all), the exact category-switch sequence, refresh from a nonempty search, and resizing back to desktop. Edge Tests 1–8 passed as previously recorded.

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
| index.html | Meet the Team | team.html | FAIL on clean checkout before fix; PASS after commit `a6b6b56` (Chrome file URL) |
| faq.html | Campus Coding Club | index.html | PASS — Home page opened |
| faq.html | Back to Home | index.html | PASS — Home page opened |
| team.html | Back to Home | index.html | PASS — Home page opened |

The four original local link checks passed, but the fresh repository initially lacked `team.html`. The tester reproduced `Cannot GET /team.html`, added the missing file in commit `a6b6b56`, and successfully opened the Team page from the fresh checkout in Chrome on 29 December (file URL). Home still appeared unstyled. See BUGS.md.

Evidence: [Team page](test-screenshots/link-home-team.webp), [FAQ Back to Home result](test-screenshots/link-faq-back-home.webp), [Bug 02 before](test-screenshots/bug-02-before.webp), and [Bug 02 after](test-screenshots/bug-02-after.webp).

## Part 2 — Exploration (30 minutes)

| Scenario | What to try | Actual observation |
|---|---|---|
| Long search | Paste a long paragraph, including a long unbroken word | PASS for the desktop paragraph: no-results text wraps and Expand all is disabled ([evidence](test-screenshots/explore-long-paragraph.webp)). FAIL for a long unbroken token at 375px: the text extends beyond the no-results box and is clipped by the viewport ([Bug 03 evidence](test-screenshots/bug-03-long-search.webp)). |
| Special characters | Search for `< > & " '` | PASS for this input — characters displayed literally, no matches, Expand all disabled ([evidence](test-screenshots/explore-special-characters.webp)). |
| Responsive layout | Resize from 375px to full width; check for horizontal overflow or clipped controls | Default 375px layout displayed four questions ([evidence](test-screenshots/explore-375px.webp)); long unbroken input overflowed (Bug 03); Clear Search restored four questions and normal layout ([evidence](test-screenshots/explore-375px-cleared.webp)). Desktop appearance shown separately; exact resize back to desktop not independently verified. |
| Expand and change category | Expand all, switch from All to Activities and Membership, inspect open items and toggle label | Partial — 29 Dec Edge screenshots show Membership with two expanded FAQs, then `club` with Membership (two open FAQs) and All (three open FAQs), with Collapse all displayed. The exact All → Activities → Membership sequence remains pending. |
| Refresh during search | Enter a keyword, refresh; check that search clears and selected category persists | Partial — Edge Test 8 supports Activities persistence and an empty search in the resulting state; refresh with a nonempty query has not been independently confirmed. |

See BUGS.md for the previously reported Escape issue, fixed Bug 02, confirmed Bug 03 and open Bug 04. The latest screenshots document actual browser states. The exact category switching and refresh steps, complete Tab order and return to desktop remain unverified. The 30-minute exploration duration is not verified.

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

**6/6 additional code-level exploratory checks passed.** The 29 December clean-checkout retest above supersedes the historical missing-target finding. New browser evidence confirms overflow for an unbroken token; the source-level mock tests did not check visual overflow. Full keyboard focus verification and the specific remaining exploratory steps are still pending. See BUGS.md for the source-audit findings to reproduce.

## Independent code-level regression rerun — 29 December 2026

AI-assisted rerun against files fetched from `feature/faq-tests`: all 27 existing logic tests passed in Node.js using a minimal DOM adapter for the test runner. Separately, executing the actual FAQ script with mock DOM controls confirmed:

- Expand all → Activities: 2 visible and 2 open, Collapse all.
- Activities → Membership: 2 visible and 2 open, Collapse all.
- Search `free` under Membership: 1 visible result.
- Simulated reload: search empty, Membership restored, 2 visible, 0 open, Expand all.

These are actual code-level results, not personal browser interactions. The independent Chromium launch was unavailable, so full keyboard focus, browser resize-back, and personal end-to-end category/refresh action sequences remain unverified.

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


## Final independent Chromium browser verification — 29 December 2026

GitHub Actions run [#30 — FAQ browser evidence](https://github.com/manohar-dev576/campus-coding-club/actions/runs/52579667820) passed on commit `fe4f227`. The AI-assisted Playwright run executed a real headless Chromium browser; it was not Enoch’s personal manual session. The following results supersede the earlier pending *automated browser* checks above.

| Scenario | Verified result | Status |
|---|---|---|
| Logic suite | 27/27 passed; deliberately incorrect expectation produced 26/27 in an isolated copy | Pass |
| Keyboard | Tab visited all 10 controls in order; visible focus outlines on each; Enter expanded and collapsed all four FAQs | Pass |
| Category switching | All → Activities → Membership; two visible open FAQs and Collapse all in each filtered category | Pass |
| Refresh with search | Membership persisted, search cleared, two FAQs restored | Pass |
| Responsive resize | After Clear Search, four FAQs and no horizontal overflow at 375px or 1366px | Pass |
| Long unbroken search | 200-character token at 375px caused horizontal overflow | Fail — confirmed Bug 03, open |
| Browser console | Zero console errors and uncaught JavaScript exceptions | Pass |

The workflow uploaded `faq-browser-evidence`, including keyboard focus and resize screenshots; available from the run page until 12 January 2027. Personal manual checks not captured by earlier screenshots are still not independently verified as personal actions. No application CSS was changed, and the known overflow was recorded rather than hidden.


## Final post-fix regression — 29 December 2026 (latest results)

[GitHub Actions #34](https://github.com/manohar-dev576/campus-coding-club/actions/runs/52581006422) passed on `d4e1b66` after the Bug 03 (`680e6ae`) and Bug 04 (`684fc97`) fixes. This latest AI-assisted Chromium run supersedes the earlier automated failure for long unbroken search.

| Check | Actual result | Status |
|---|---|---|
| Logic tests | 27/27 passed | Pass |
| Keyboard | All ten focusable controls visited in order, focus visible, Enter toggled all four questions | Pass |
| Category / refresh | Category switching and refresh from a nonempty search passed | Pass |
| Bug 03 | 200 and 5000 unbroken characters wrapped at 375px and 1366px; no page or box overflow; Clear Search restored four FAQs | Pass — fixed |
| Bug 04 | Styled Home header, cards and button at 375px and 1366px; no horizontal overflow | Pass — fixed |
| Navigation | FAQ → Home → Team → Home worked at both widths | Pass |
| Console | Zero console errors or uncaught JavaScript exceptions | Pass |

Screenshot evidence: `faq-browser-evidence` artifact from the linked run, including the four post-fix mobile and desktop screenshots. The original screenshot evidence remains in `test-screenshots/`. Edge 8/8 manual-results record remains unchanged. Full keyboard and exploration checks were completed by automation; uncaptured personal Windows actions remain unverified.


## Final personal manual keyboard retest — 29 December 2026

Tester: Enoch Isreal, Windows Google Chrome, local `fresh-check/faq.html` after pulling `93ef98e`. The tester confirmed that Tab, Enter, and Esc all worked correctly during the guided manual retest. This update supersedes the earlier pending personal keyboard verification.

| Test | Observed result | Status | Evidence |
|---|---|---|---|
| 10 — Tab navigation | Tester confirmed keyboard navigation; a blue focus outline is visible around the first FAQ question | Pass | [Question focus](test-screenshots/manual-keyboard-question-focus.webp) |
| 10 — Enter to expand | All four answers expanded; button reads Collapse all | Pass | [Expanded](test-screenshots/manual-keyboard-expanded.webp) |
| 10 — Enter to collapse | All four answers collapsed; button reads Expand all | Pass | [Collapsed](test-screenshots/manual-keyboard-collapsed.webp) |
| 9 — Escape to clear search | Search field empty and visibly focused, four questions restored | Pass | [Escape and focus](test-screenshots/manual-keyboard-escape-focus.webp) |

The tester confirmed the key actions in chat; still screenshots support the shown outcomes, not a recording of every keystroke or every focus stop. All ten focus stops were independently verified by Chromium automation in [GitHub Actions #34](https://github.com/manohar-dev576/campus-coding-club/actions/runs/52581006422). The remaining category-switch, refresh, and resize scenarios passed in automation; not all were recorded as personal manual sequences.

Final status: manual keyboard retest passed; Chrome manual tests 1–10 passed (Test 9 on retest), Edge 1–8 passed, 27/27 logic tests passed, Bug 02/03/04 fixed and retested. Bug 01 is a historical report not reproduced on retest.

## Final personal manual verification - 30 December 2026

| Test | Actual result | Status |
|---|---|---|
| Keyboard Tab order | All 10 focus stops verified | Pass |
| Category switching | Activities and Membership displayed two expanded questions each | Pass |
| Refresh during search | Search cleared and selected category persisted | Pass |
| Responsive resize | Mobile to desktop layout worked without overflow | Pass |
| Link navigation | FAQ to Home to Team to Home worked | Pass |

The tester personally confirmed all the above results.
All remaining personal manual checks are completed.
