# Feedback → Change Map — Template

The heart of the evidence pack. For every piece of tester feedback, record
what was said, what you did about it, which build shipped the change, and
whether the tester confirmed it. "Tester said X → we shipped Y in v1.2.4,
tester confirmed" is the proof that your closed test was real engagement,
not 12 silent opt-ins.

Log feedback as it arrives — reconstructing this from memory the night
before you apply is how entries get invented. Never invent one.

## Map

| # | Date | Tester | Feedback (short quote or summary) | Disposition | Shipped in | Tester confirmed? |
|---|---|---|---|---|---|---|
| 1 | YYYY-MM-DD | T-00 | "…" | Fixed — … | v0.0.0 | yes / no / pending |
| 2 | YYYY-MM-DD | T-00 | "…" | Shipped — … | v0.0.0 | |
| 3 | YYYY-MM-DD | T-00 | "…" | Won't fix — reason: … | — | n/a |
| 4 | YYYY-MM-DD | T-00 | "…" | Duplicate of #1 | — | n/a |
| 5 | YYYY-MM-DD | T-00 | "…" | Needs more info — asked tester | — | pending |

### Dispositions

- **Fixed / Shipped** — name the build. A change that never shipped during
  the window is a plan, not evidence.
- **In testing** — shipped to the closed track, awaiting tester
  confirmation. Chase the confirmation; it's worth more than the fix alone.
- **Won't fix** — legitimate, if you say why (out of scope, conflicts with
  design, can't reproduce after trying). A reasoned "no" still shows
  engagement.
- **Duplicate** — link to the original entry instead of double-counting.
- **Needs more info** — record that you asked. Follow up before applying;
  open threads read as ignored feedback.

## Worked example (synthetic)

> **T-04:** "Keyboard covers the connect button on small screens" →
> **Fixed in v1.2.4** (window insets handling); T-04 confirmed on the new
> build.

See the [sample pack](../sample/evidence-pack-sample.md) for a full map.

## Before you apply

- [ ] Every feedback entry in the [tester log](tester-log.md) appears here
      with a disposition — counts match.
- [ ] At least a few entries end in a shipped build + tester confirmation.
- [ ] No entry claims a fix, quote, or confirmation that didn't happen.
- [ ] Screenshots or crash reports referenced here actually exist and are
      filed with the pack (tester codes only, no names/emails visible).
- [ ] Feedback spans the window, not just day one — if it's front-loaded,
      prompt testers on the latest build and log what comes back.
