# Production Application Answers — Worksheet

Draft each production-access answer from your evidence, not from optimism.
Every claim below should trace back to a row in your
[tester log](tester-log.md) or an entry in your
[feedback→change map](feedback-to-change-map.md). If a claim has no source
row, either go get the evidence or delete the claim.

> Question wording in Play Console changes over time. Treat the prompts
> below as the topics Google evaluates, and re-check the exact questions in
> Console when you apply. This worksheet is not legal or policy advice.

## Evidence summary (fill in first)

```
App: <package name>
Closed test window: YYYY-MM-DD → YYYY-MM-DD
Testers opted in: __ (≥12) · Active ≥3 days: __ · Feedback entries: __
Builds shipped during window: __ · Feedback→change links: __
```

## 1. How did you recruit your testers?

- Sources used (from the log's Source column): …
- Opted in: __ · Active on ≥3 days: __
- Draft: "…"

*Watch out:* group members ≠ opted-in testers. Only count people who
accepted the closed-test invite.

## 2. What feedback did you receive, and what did you change because of it?

- Feedback entries: __ · Led to shipped changes: __
- Strongest 3–6 examples (tester code, quote, build, confirmation):
  1. …
  2. …
  3. …
- Draft: "…"

*Watch out:* an empty or vague feedback answer is the classic rejection
shape. Specific quotes tied to shipped builds are the evidence.

## 3. How did testers use the app? What did they exercise?

- Core flows tested: …
- Paid tier / purchases tested by: … (if applicable)
- Devices / Android versions covered, if you know them: …
- Draft: "…"

## 4. How do you know the app is ready for production users?

- Bugs found in testing and their fixes (with builds): …
- Regression tests or re-tests after fixes: …
- Known limitations you're shipping with, stated plainly: …
- Draft: "…"

## 5. Gaps — name them before Google does

- Opted in but never opened the app: __ testers → buffer recruited? …
- Feedback concentrated in one part of the window? …
- Anything untested (paid tier, a core flow, a device class)? …
- What you did about each gap, or why it's acceptable: …

Naming a gap and your response reads as a developer who actually ran a
test. Hiding it reads as the opposite.

## Final check before submitting

- [ ] Every number above matches the tester log and feedback map exactly.
- [ ] No tester names or email addresses anywhere in the answers or
      attachments — codes only.
- [ ] No claim of activity, feedback, fixes, or confirmations that didn't
      happen. Nothing bought: no paid testers, installs, or reviews.
- [ ] Answers describe *this* window's evidence, including a second window
      if you were previously asked for more testing — and what changed
      since the last application.
- [ ] You understand this pack organizes your real evidence; it does not
      guarantee approval. Google decides.
