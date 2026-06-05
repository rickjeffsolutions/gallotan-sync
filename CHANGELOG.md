# CHANGELOG

All notable changes to GallotanSync are documented here. I try to keep this up to date.

---

## [2.4.1] - 2026-05-28

- Hotfix for the ZDHC MRSL export bug where chrome VI concentrations above 0.5 mg/L were getting truncated in the PDF output — caught this because a customer in Portugal nearly sent a bad report to H&M (#1337)
- Fixed violation predictor not resetting the 48-hour countdown after a manual discharge override was logged
- Minor fixes

---

## [2.4.0] - 2026-04-09

- Overhauled the tanning bath chemistry dashboard to support split-float vegetable/chrome mixed liquor tracking — previously you had to log these as two separate bath events which nobody was actually doing (#892)
- EPA Form DMR pre-fill now pulls permit thresholds directly from the facility profile instead of requiring manual entry each reporting cycle; this one was long overdue
- Added a "soft breach" warning state to the discharge event log for readings that are within 10% of permit limits, distinct from the full violation flag (#441)
- Performance improvements

---

## [2.3.2] - 2026-02-14

- Patched an issue where the effluent pH rolling average was calculated against UTC midnight instead of the facility's local timezone — this was silently skewing overnight discharge summaries for tanneries outside EST (#908)
- The violation predictor model now accounts for temperature-adjusted Cr(VI) oxidation rates; the old linear estimate was optimistic in summer months

---

## [2.2.0] - 2025-08-03

- Rewrote the report generation pipeline for ZDHC Wastewater Framework v2.1 compliance — the old template structure was incompatible with what buyers are actually accepting now, found this out the hard way
- Added bulk import for historical discharge logs via CSV, including a column-mapping UI that handles the three or four different formats I've seen tanneries export from legacy SCADA systems (#771)
- First pass at multi-facility support under a single account; still pretty rough around the edges but the data model is solid now
- Performance improvements and some refactoring of the chem tracking module that probably won't affect anyone