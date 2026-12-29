# Bug reports â€” Campus Coding Club

This report distinguishes the tester's earlier Chrome observation from partially evidenced exploratory checks and pending scenarios. Do not count an untested scenario as a bug or a pass.

## Bug 01 â€” Escape does not clear FAQ search (reported)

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

## Exploration log â€” 29 December evidence and outstanding checks

- Long search input: Pending
- Special characters: Pending
- 375px to desktop resize: Pending
- Expand all then change category: Partial â€” Edge screenshots show two expanded Membership FAQs and three expanded All-category FAQs with `club` search active and Collapse all shown. The exact All â†’ Activities â†’ Membership sequence is not confirmed.
- Refresh with search entered: Partial â€” Edge Test 8 supports the final Activities selection and empty field, but a refresh from a nonempty search still needs confirmation.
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

 ## Bug 02 â€” Broken Meet the Team link

- Page: index.html
- Browser: Google Chrome
- Steps: Open Home and click Meet the Team.
- Expected result: The Team page should open.
- Actual result: I saw the error message "Cannot GET /team.html".
- Severity: High
- Status: Fixed in commit a6b6b56, retested on 29 December 2026.

## AI-assisted findings to reproduce
### Candidate 03 â€” Long unbroken search text may overflow the no-results box

- Page: `faq.html`; browser reproduction pending.
- Steps: Set viewport to 375px, enter a long unbroken string (for example 200 repeated letters), and inspect the no-results box and horizontal scrolling.
- Expected: Message stays inside the viewport with no horizontal overflow.
- Actual source finding: The no-results message includes the search term and its CSS rule does not specify word wrapping. A layout issue is possible, but neither overflow nor clipping was observed in a browser.
- Proposed severity: Low or Medium depending on observed impact; not assigned until reproduction.
- Screenshot: Pending personal reproduction; suggested filename `test-screenshots/bug-03-long-search.webp`.
- Status: Hypothesis only, not counted as a confirmed bug.

## Bug 04 â€” Home page appears unstyled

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

