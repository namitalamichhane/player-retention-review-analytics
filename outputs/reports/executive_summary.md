# Player Retention & Review Analytics — Executive Summary

## 1. Business Objective
Evaluate whether moving the first progression gate in *Cookie Cats* from Level 30 (`gate_30`) to Level 40 (`gate_40`) improves player retention, and combine quantitative A/B test results with NLP review analytics to identify key drivers of early player churn.

## 2. Part 1: A/B Test Findings (n = 90,189 Players)
- **Sample Ratio Mismatch (SRM):** Group sizes (`gate_30`: 44,700 vs. `gate_40`: 45,489) triggered a mild SRM flag ($\chi^2 = 6.90, p = 0.0086$), documented as a randomization pipeline check.
- **Day-1 Retention:** `gate_30` achieved **44.82%** vs. `gate_40` at **44.23%** ($+0.59\text{ pp}$ lift, $p = 0.0744$ — not statistically significant).
- **Day-7 Retention:** `gate_30` achieved **19.02%** vs. `gate_40` at **18.20%** ($+0.82\text{ pp}$ lift, $p = 0.0016$ — statistically significant).
- **Bootstrap Validation:** 99.9% probability that keeping the progression gate at Level 30 produces higher 7-day retention.
- **Recommendation:** **Keep the progression gate at Level 30.** Enforcing an earlier break prevents player fatigue (hedonic adaptation) and sustains Week-1 engagement.

## 3. Part 2: Player Review NLP Analytics (n = 2,000 Reviews)
- Scraped 2,000 Google Play reviews and extracted n-gram complaint clusters from 1- and 2-star reviews to surface recurring friction points (ads frequency, level difficulty spikes, and progression bottlenecks) to guide live-ops improvements.