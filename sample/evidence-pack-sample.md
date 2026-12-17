# Play Evidence Pack — Sample

> **SYNTHETIC SAMPLE.** Every tester, date, quote, and number below is
> invented to show the shape of a finished pack. This is not a real closed
> test, not real feedback, and not evidence of any Google decision. Your
> pack is built from your real tester log — we never fabricate evidence.

```
Evidence Pack · com.example.app · Closed test 2026-11-25 → 2026-12-09
Testers opted in: 14 · Continuously opted in ≥14 days by Dec 9: at most 3 (only Nov 25 joiners can qualify) · Active ≥3 days: 11 · Feedback entries: 17
⚠️ This sample does NOT yet meet the application requirement (12 testers continuously opted in for 14 days) — engagement is listed separately from the eligibility gate.
Builds shipped during window: 3 · Feedback→change links: 6
```

## Tester activity (summary)

Testers are identified by code (T-01, T-02, …), never by name or email, so
the pack can be shared without exposing anyone's contact details.

| Tester | Opted in | Active days | Feedback entries | Builds tested |
|---|---|---|---|---|
| T-01 | Nov 25 | 9 | 3 | 1.2.3, 1.2.4 |
| T-02 | Nov 25 | 7 | 2 | 1.2.3, 1.2.4 |
| T-03 | Nov 27 | 5 | 2 | 1.2.4 |
| T-04 | Nov 25 | 6 | 2 | 1.2.3, 1.2.4 |
| T-05 | Nov 28 | 4 | 1 | 1.2.4 |
| T-06 | Nov 26 | 8 | 2 | 1.2.3, 1.2.4, 1.2.5 |
| T-07 | Nov 27 | 5 | 1 | 1.2.4 |
| T-08 | Nov 29 | 3 | 1 | 1.2.4 |
| T-09 | Nov 26 | 6 | 1 | 1.2.3, 1.2.4 |
| T-10 | Nov 30 | 4 | 1 | 1.2.4, 1.2.5 |
| T-11 | Dec 01 | 3 | 1 | 1.2.5 |
| T-12 | Nov 28 | 0 | 0 | — |
| T-13 | Dec 02 | 0 | 0 | — |
| T-14 | Dec 03 | 0 | 0 | — |

## Feedback → change mapping (what Google reads)

Each entry ties a real tester report to a shipped change and, where
possible, the tester's own confirmation. This is the section an empty
feedback column can't produce.

1. **T-04:** "Keyboard covers the connect button on small screens" →
   **Fixed in v1.2.4** (window insets handling); T-04 confirmed.
2. **T-07:** "Clipboard paste garbles Chinese text" →
   **Fixed in v1.2.4** (UTF-8 clipboard path); screenshot attached to log.
3. **T-02:** "Want dark mode" →
   **Shipped in v1.2.5 beta**, in testing during the window.
4. **T-09:** "Crash on rotation" →
   Reproduced, **fixed in v1.2.4**, regression test added.
5. **T-01:** "First-run setup takes too many steps" →
   **Shortened in v1.2.5** (merged two setup screens); T-01 re-tested.
6. **T-06:** "Session drops after screen lock" →
   **Fixed in v1.2.5** (reconnect on resume); T-06 confirmed.

Remaining feedback entries (11 of 17) were minor or duplicate reports,
logged with disposition in the full pack.

## Production application draft (excerpt, from the evidence above)

> *How did you recruit testers?* Reciprocal testing communities plus
> existing users; 14 opted in; at most 3 continuously opted in ≥14 days so far — not yet eligible to apply. 11 active on ≥3 days (activity log above).
>
> *What feedback did you receive, and what did you change because of it?*
> 17 feedback entries during the window; 6 led to shipped changes (listed
> above), each confirmed by the reporting tester where noted. Three builds
> shipped during the closed test (1.2.3 → 1.2.4 → 1.2.5).
>
> *How do you know the app is ready for production users?* Core flows were
> exercised across 11 active testers on multiple builds; the crash and
> data-corruption reports found in testing were fixed and regression-tested
> before applying. Known gaps are listed below rather than hidden.

## Gaps flagged before you apply ⚠️

- 3 testers (T-12–T-14) opted in but never opened the app — recruit 2–3
  buffer testers so the active count doesn't depend on no-shows.
- No feedback on the paid tier — ask 2 active testers to exercise it this
  week and log what they report.
- Feedback is concentrated in the first week — prompt testers again after
  the latest build so engagement spans the whole window.

---

*Synthetic sample pack. Yours is built from your real log — tester codes
only, no names or emails — and we never fabricate evidence. No tester
service, no approval guarantee: Google decides.*
