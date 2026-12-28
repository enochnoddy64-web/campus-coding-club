# Bug reports — Campus Coding Club

This report distinguishes the tester's earlier Chrome observation from new exploratory checks, which have not yet been performed. Do not count an untested scenario as a bug or a pass.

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

## Exploration log — awaiting personal observations

- Long search input: Pending
- Special characters: Pending
- 375px to desktop resize: Pending
- Expand all then change category: Pending
- Refresh with search entered: Pending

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
