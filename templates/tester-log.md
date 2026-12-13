# Tester Log — Template

One row per tester, updated through the whole closed-test window. This log
is the raw material for your evidence pack: if it isn't logged here, it
can't be claimed in the production application.

**Privacy rule:** identify testers by code only (`T-01`, `T-02`, …). Keep
names and email addresses in a separate private file that never goes into
the pack, a repo, or a screenshot. The `.gitignore` in this repo already
excludes `private/` and `*.private.*` files — keep real contact details
there.

**Window:** `YYYY-MM-DD` → `YYYY-MM-DD` (14 days minimum, ≥12 opted in)

| Tester | Opted in | Source | Active days | Feedback entries | Builds tested | Paid tier tested? | Notes |
|---|---|---|---|---|---|---|---|
| T-01 | YYYY-MM-DD | reciprocal community | 0 | 0 | 1.0.0 | no | |
| T-02 | YYYY-MM-DD | existing user | 0 | 0 | 1.0.0 | no | |
| T-03 | YYYY-MM-DD | community post | 0 | 0 | — | no | opted in, not yet opened |

A CSV version of this table is in [`tester-log.csv`](tester-log.csv) if you
prefer a spreadsheet.

## How to fill it in

- **Opted in** — the date the tester accepted the closed-test invite in
  Play, *not* the date they joined your group/list. Group members who never
  opt in don't count toward the 12, and claiming they do is the classic
  trap.
- **Source** — how you recruited them (reciprocal community, existing
  users, community post, …). Google asks; answer from this column.
- **Active days** — distinct days the tester actually used the app, from
  their reports or your analytics. Don't estimate upward; a tester who
  never opened the app is `0`, and that's useful signal, not a failure to
  hide.
- **Feedback entries** — count of distinct reports from this tester. Each
  one should also appear in the
  [feedback→change map](feedback-to-change-map.md) with a disposition.
- **Builds tested** — every version they ran during the window. Shipping
  fixes mid-window and having testers re-test them is strong evidence.
- **Paid tier tested?** — if your app has a paid tier, at least a couple of
  testers should exercise it before you apply. "No feedback on the paid
  tier" is a gap worth closing early.

## Weekly check (2 minutes)

- [ ] ≥12 testers opted in, with buffer for no-shows?
- [ ] How many are active on ≥3 days? Who opted in but never opened it?
- [ ] Feedback entries this week — is engagement spread across the window
      or all in week one?
- [ ] Any build shipped in response to feedback? Logged in the map?
- [ ] Paid tier exercised by anyone yet?

## Never do this

- Don't backfill activity or feedback that didn't happen.
- Don't count group members, waitlist signups, or installs outside the
  closed track as opted-in testers.
- Don't buy testers, installs, or reviews. If the numbers are thin, recruit
  more real testers or run the window longer — that's the honest fix, and
  it's what the evidence needs to show.
