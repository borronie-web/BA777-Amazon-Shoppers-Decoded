# Amazon Shoppers Decoded: Segments, Life Events, Retention, and Cross-Sell Opportunities

**Course:** BA777 Business Analytics Toolbox, Boston University Questrom, Fall 2026
**Team:** A02

## Team members
- Aqsa Siddique
- Carly Barry
- Emanuele Borroni
- Samarth Karan

## Links
- **Website (Vercel):** https://ba777-a02-amazon-shoppers.vercel.app/
- **Tableau dashboard, Page 1 (Who Spends, What They Buy, and When):** https://us-east-1.online.tableau.com/t/msbafall2026/views/A02AmazonShoppersDecoded-Lens/Page1WhoSpendsWhatTheyBuyandWhen
- **Tableau dashboard, Page 2 (How to Win, Keep, and Grow Them):** https://us-east-1.online.tableau.com/t/msbafall2026/views/A02AmazonShoppersDecoded-Lens/Page2HowtoWinKeepandGrowThem

## Project summary
Retailers often segment customers by demographics, but demographics alone predict behavior poorly. We analyzed 1,737,058 Amazon purchase lines (January 2018 to October 2022) from 5,015 U.S. households, linked to a household survey, to find which shoppers to target with which offer.

Key findings:
- Spend is driven by **how often** households order, not by basket size. The top 10% of spenders place 5x the order days of everyone else (7.62 vs. 1.53 a month), but spend only 1.3x more per order day.
- Households whose first order is **pet food** place a second order within 30 days 78.6% of the time. For downloadable video games the figure is 42.9%, and for all households it is 64.7%.
- Median repeat cycles run from **66 to 161 days** across the top categories.

These findings are associations, not proof of cause, so our recommendations are things to test.

## Data
- **Source:** Open e-commerce 1.0, by Berke, A., Calacci, D., & Pentland, A. (2024), *Scientific Data*.
- **Download:** Harvard Dataverse, https://doi.org/10.7910/DVN/YGLYDY
- **License:** CC0 1.0 Universal (public domain).

## Tools
- Google BigQuery (SQL), run in a Colab notebook
- Tableau Cloud (a 2-page dashboard)
- Vercel (an interactive stakeholder website)

## Files in this repository
- `A02-Amazon-Shoppers-Decoded.ipynb`: the final team project report and notebook
- `Amazon Shoppers, Decoded - BA777 Team A02.pdf`: the presentation slides
- `A02-Prompts-File.md`: the prompts used to build the website
