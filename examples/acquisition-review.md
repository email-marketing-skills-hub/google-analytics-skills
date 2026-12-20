# Worked example: a GA4 acquisition review

Synthetic figures for two complete 28-day windows with the same weekdays, property and time zone. Channels use **Session default channel group**. Signup is one designated GA4 key event; the API fixture includes the count of sessions in which it occurred.

| Session channel | Prior sessions | Current sessions | Prior signup sessions | Current signup sessions |
| --- | ---: | ---: | ---: | ---: |
| Organic Search | 800 | 1,050 | 32 | 42 |
| Paid Search | 500 | 350 | 35 | 21 |
| Direct | 700 | 800 | 28 | 32 |
| Total | 2,000 | 2,200 | 95 | 95 |

**Finding:** Sessions rose 10%, and the signup-session count stayed at 95. The signup-session rate fell from 4.75% to 4.32%, or 0.43 percentage points. Organic Search contributed +250 sessions, Paid Search −150, and Direct +100. Organic Search's signup-session rate held at 4%; Paid Search's fell from 7% to 6%, based on smaller counts.

**What this doesn't prove:** These figures do not measure incrementality, identify users, or reconcile to ad-platform conversions. Channel comparisons are descriptive.

**Next check:** Pull the same two windows split by Session source/medium and organic landing page where compatible. Compare the changes in traffic mix before changing budgets or interpreting the signup-rate change as a landing-page issue. Check campaign dates and tag changes on Paid Search.

If only total key-event counts are available, don't divide them by sessions and call the result the share of sessions with a signup. Ask for the session-level KPI or report event counts and sessions separately.
