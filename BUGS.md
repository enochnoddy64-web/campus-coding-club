# Bug reports — Campus Coding Club

This report distinguishes the tester's earlier Chrome observation from screenshot-confirmed defects and pending scenarios. The 29 December update was assembled with AI assistance from the tester's screenshots and existing repository documentation. Do not count an untested scenario as a bug or a pass.

## Bug 01 — Escape does not clear FAQ search (reported)

- Page and browser: `faq.html`, Google Chrome on the tester's Windows laptop
- Steps to reproduce (as reported during Test 9):
  1. Refresh the FAQ page.
  2. Press Tab until the search field receives focus.
  3. Type `learn`.
  4. Press Escape.
- Expected result: The search field becomes empty and retains keyboard focus.
- Actual result: The tester reported Escape did not work and the search still displayed `learn`.
- Severity: High (the required keyboard-clear action did not work in the reported session).
- Screenshot: Earlier screenshot supplied in chat; intended repository filename `test-screenshots/bug-01-escape-not-clearing.png` (not yet saved in repository).
- Status: Not reproduced on the 28 December Chrome retest. The supplied screenshot shows only `a` after the requested Escape-and-type sequence. The earlier failure is retained as a historical report; the cause remains unconfirmed.
- Retest evidence: [test-09-escape-retest.webp](test-screenshots/test-09-escape-retest.webp).

## Exploration log — 29 December evidence and outstanding checks

- Long search input: Desktop paragraph wraps normally; long unbroken token overflows at 375px (confirmed Bug 03).
- Special characters: Characters displayed literally and no matches shown; Expand all disabled.
- Responsive layout: default 375px layout visible; long token overflow confirmed; clearing the search restores four questions and normal layout. Exact resize back to desktop not confirmed.
- Expand all then change category: Partial — Edge screenshots show two expanded Membership FAQs and three expanded All-category FAQs with `club` search active and Collapse all shown. The exact All → Activities → Membership sequence is not confirmed.
- Refresh with search entered: Partial — Edge Test 8 supports the final Activities selection and empty field, but a refresh from a nonempty search still needs confirmation.
- Full 30-minute exploration session: Not verified.

## New bug report template

- Bug title:
- Page and browser:
- Steps to reproduce:
  1. 
  2. 
- Expected result:
- Actual result:
- Severity: High / Medium / Low
- Screenshot filename: `test-screenshots/...`

If no further issues are observed, list the exploration actions actually performed and their actual results here instead of inventing defects.

## Bug 02 — Meet the Team link is broken

- Page: index.html
- Browser: Google Chrome
- Steps: Open Home and click Meet the Team.
- Expected result: The Team page should open.
- Actual result: I saw the error message "Cannot GET /team.html".
- Severity: High
- Before: [bug-02-before.webp](test-screenshots/bug-02-before.webp).
- After: [bug-02-after.webp](test-screenshots/bug-02-after.webp).
- Retest: The fresh checkout opened `team.html` in Chrome using the file URL after the missing file was added. The Team page and both member cards were displayed.
- Status: Fixed in commit a6b6b56, retested on 29 December 2026.

## Bug 03 — Long search text overflows the no-results box

- Page and browser: `faq.html`, Google Chrome, Windows, responsive viewport 375px (29 December 2026).
- Steps to reproduce:
  1. Open the FAQ page and select All.
  2. Set the responsive viewport width to 375px.
  3. Enter a long unbroken string, for example 200 repeated lowercase a characters.
- Expected result: The no-results message wraps inside its box and remains readable, with no horizontal overflow.
- Actual result: The supplied screenshot shows the red no-results message extending past its box and being cut off at the right edge of the mobile viewport. Expand all is disabled as expected.
- Severity: Medium (mobile readability/layout is affected; clearing search restores the page).
- Screenshot: [bug-03-long-search.webp](test-screenshots/bug-03-long-search.webp).
- Recovery evidence: [explore-375px-cleared.webp](test-screenshots/explore-375px-cleared.webp).
- Status: Confirmed from the tester's screenshot; not fixed.
- Suggested technical fix (not applied): add `overflow-wrap: anywhere;` to the `#noResults` CSS rule and retest long text at mobile and desktop widths.

## Bug 04 — Home page appears unstyled

- Page and browser: `index.html`, Google Chrome on the tester's Windows laptop (29 December 2026).
- Steps to reproduce:
  1. Open the FAQ page.
  2. Scroll to How to Join.
  3. Click Back to Home.
- Expected result: The Home page opens with its intended stylesheet and styled layout.
- Actual result: The Home page opens, but displays default serif text, plain links, and no colored header or styled cards. The supplied screenshot documents the appearance. The branch's `home.css` file is empty, which supports the styling finding; the exact local stylesheet contents are not independently inspected.
- Severity: Low (visual appearance; navigation still works).
- Screenshot: [link-faq-back-home.webp](test-screenshots/link-faq-back-home.webp).
- Status: Visual issue observed in the tester's local screenshots; styling fix not performed as this assignment is a testing exercise.

