# Findings log

Problems found while verifying the agent, and what was done about them. The course brief asks teams to describe failed tests accurately; this is that record.

## 1. Year-over-year compared the wrong month after a data gap (found 2026-11-19, fixed)

**How it was found:** the first live run of `verify/verify_fred.py`. Its hand-calculation row for CPIAUCSL showed the October 2026 y/y change being compared with **September 2025**, not October 2025.

**Cause:** FRED has no October 2025 value for CPIAUCSL or UNRATE. The 2025 federal government shutdown cancelled those releases. The agent calculated y/y as "12 rows back", which skips over the gap and lands 13 months back. The checker made the same mistake because it also counted rows, so the first report wrongly showed PASS. Two pieces of code agreeing doesn't prove either is right.

**Effect:** the saved October 2026 CPI y/y (4.08%) was a 13-month change, overstated compared with a true 12-month change. Every month from November 2025 onward was also measured against the wrong base month.

**Fix:**
- y/y is now matched **by date** (the same month one year earlier), in the agent and in the checker.
- When the year-earlier value doesn't exist, y/y is left **blank** and the run raises a `calc_gap` review flag. It is never estimated. For October 2026 this means CPI y/y is blank until the committee decides how to report it.
- The dashboard headline now always belongs to the latest date. Before the fix it would have shown September's y/y under an October label.
- Saved CSVs were rebuilt once from FRED. This is the one exception to "never rewrite saved rows", and it is logged here.
- New tests: `test_yoy_matches_by_date_across_a_data_gap`, `test_headline_is_blank_not_stale_when_yoy_cannot_be_computed`.

**Still open, for Archway:** how does the committee report October 2025 and October 2026 y/y? Options: leave blank, use BLS's published 12-month figure if one exists, or note the gap in the meeting. The agent will not guess.

## 2. Related: "change from prior month" spans two months after the gap

For UNRATE, the November 2025 `change` is measured against September 2025, because October 2025 doesn't exist. The CSV now records this in the `prior_date` column, so it's visible instead of implied.

## Note: indicator change (2026-11-22)

After the macro team interview, the tracked indicators changed from CPI / unemployment / 10Y–2Y to the risk-free rate (DGS10, placeholder maturity), headline CPI and core CPI. The UNRATE and T10Y2Y CSVs were removed. Finding 1 still applies, because CPI and core CPI both lack an October 2025 value.

## Check: release calendar against the official BLS schedule (2026-11-22, passed)

The first live run listed the next CPI and core CPI release as 2026-12-10 (November 2026 data), read from FRED's release schedule. The BLS CPI release schedule (bls.gov/schedule/news_release/cpi.htm) lists November 2026 CPI for Dec. 10, 2026, 8:30 AM. They match. The same BLS page confirms the October 2025 CPI release was canceled (2025 lapse in appropriations), which is the gap behind Finding 1.

## Finding 3: the October 2025 CPI gap kept raising the same review flag (fixed 2026-12-01)

BLS never published October 2025 CPI (2025 shutdown), so the October 2026 y/y for CPI and core CPI
can't be calculated. Each run flagged it again as REVIEW, so the queue never cleared.

Fix: `known_gaps` in `config/indicators.yaml` lists source holes the team has checked. A y/y that needs
one is still left blank (never estimated), but it shows as a NOTE instead of a REVIEW item, and the
dashboard and workbook show the newest y/y that *can* be calculated, with its own month
(e.g. "3.7% · Sep 2026"). A gap that is not on the list still raises a REVIEW flag.
This one goes away by itself after the December 10, 2026 release (November 2026 vs November 2025).
