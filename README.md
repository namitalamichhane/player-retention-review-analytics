# Player Retention & Review Analytics

End-to-end game analytics project combining **A/B test hypothesis testing** (90,189 players) with **NLP review sentiment and churn-driver extraction** (2,000 Google Play reviews) for *Cookie Cats*.

## Key Results
- **Keep the progression gate at Level 30 (`gate_30`):** Moving the gate to Level 40 (`gate_40`) causes a statistically significant **-0.82 percentage point drop in Day-7 retention** (19.02% vs. 18.20%, $p = 0.0016$; 99.9% bootstrap confidence).
- **Identified Top Churn Drivers:** Analyzed 1- and 2-star player reviews using n-gram frequency modeling to pinpoint gameplay friction and monetization complaints.

![A/B Test Results](outputs/charts/01_ab_test_results.png)
![Review Sentiment and Churn Drivers](outputs/charts/02_review_sentiment_topics.png)

## Project Structure
- `notebooks/01_ab_testing_eda.ipynb` — Data quality checks, SRM chi-square test, two-proportion Z-tests, and bootstrap resampling.
- `notebooks/02_player_review_nlp.ipynb` — Google Play review scraping, rating sentiment classification, and n-gram complaint extraction.
- `outputs/charts/` — High-resolution visualizations exported for reporting.
- `outputs/reports/executive_summary.md` — Full business takeaways and product recommendations.