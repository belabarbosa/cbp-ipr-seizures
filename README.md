# CBP IPR Seizures — Data Analysis Case Study

Analysis of U.S. Customs and Border Protection's public Intellectual Property Rights (IPR) seizure records (FY2019–FY2023), exploring how enforcement activity actually evolved and what that means for resourcing and risk-monitoring decisions.

**[Live Dashboard →](https://belabarbosa.github.io/cbp-ipr-seizures/)** <!-- goes live once GitHub Pages is enabled in Phase 5 -->

![Dashboard preview](dashboard_screenshot.png)

## The Question

Framed for a CBP Executive Leadership audience: how has the IPR seizure landscape evolved between FY2019 and FY2023, and where should risk monitoring and inspection resourcing focus next?

## Data

- **Source:** Public CBP IPR Seizures dataset, FY2019–FY2023. <!-- add the exact source URL/portal here -->
- **Scope:** 444,113 line items across 121,751 individual seizure cases
- **Fields:** fiscal year, trading partner (country of origin), mode of transportation, product category, and MSRP (estimated retail value)

## Methodology

The analysis followed a structured 7-step framework rather than an open-ended exploration:

1. **Business context** — defined the audience, the core question, and the decision at stake
2. **Data understanding** — profiled the dataset's structure, cardinality, and quality
3. **Hypotheses** — formulated 8 testable hypotheses tied to the business question
4. **Analysis** — tested each hypothesis with regression trend analysis, chi-square tests of independence, Kruskal-Wallis tests, and a Gini coefficient for value concentration
5. **Insights** — reorganized findings from hypothesis-by-hypothesis into a metric-decomposition view (overview → drivers → opportunities) for faster executive reading
6. **Recommendations** — 4 priority actions ranked by how actionable they are today
7. **Automation** — *(in progress)*

## Key Findings

- **The top-line number is misleading on its own:** seizure case volume fell 28.5% (FY19→FY23), while total seized value rose 77% and case complexity more than doubled (+123% average line items per case).
- **Origin risk diversified away from named partners:** China and Hong Kong's combined share fell from 81% to 46% of seizures, while an unlabeled "Other Countries" bucket grew to 44% — now the largest single origin group.
- **Cargo carries a disproportionate value risk:** just 8% of cases but 43% of total value, with its case share hitting a 5-year high in FY23.
- **Product risk is consolidating, not diversifying:** apparel and handbags now account for 56% of all seizures, the opposite of an initially expected shift toward electronics or pharmaceuticals.

## Recommendations

1. Reallocate inspection scrutiny toward the Cargo channel (highest value-at-risk per case)
2. Refresh country-category risk profiles (4 of 6 trading partners changed their leading category FY19→FY23)
3. De-aggregate the "Other Countries" bucket before treating it as a targeting priority
4. Avoid resourcing cuts justified by falling case counts alone — value and complexity are both rising

## Dashboards

Two versions of the same analysis, built to show how structure changes for different audiences:

- **[Insights dashboard](https://belabarbosa.github.io/cbp-ipr-seizures/)** — the same findings reorganized by metric decomposition (Overview → Levers → Opportunities), built for a fast executive read *(this is the main "Live Dashboard" link above)*
- **[Hypothesis-based dashboard](https://belabarbosa.github.io/cbp-ipr-seizures/hypotheses.html)** — each of the 8 hypotheses tested individually, with supporting data, a chart, and a verdict (confirmed / partially confirmed / refuted)

Both are self-contained HTML/CSS/JavaScript files — no backend, no charting library, no BI tool. All data is embedded directly in the page.

## Tools & Method

- Python, Pandas
- Statistical hypothesis testing (trend regression, group comparisons, concentration analysis)
- Custom HTML, CSS, JavaScript (canvas-based charts)
- AI-assisted analysis workflow (Claude, Anthropic) — used as a co-analyst directed through the 7-step framework above, with outputs reviewed and corrected at each stage rather than accepted as-is

## Disclaimer

This is an independent personal project using a publicly available CBP dataset. It is **not affiliated with, endorsed by, or an official work product of** U.S. Customs and Border Protection or the Department of Homeland Security, and was built independently of my work as a federal contractor. The dashboard's visual style is inspired by cbp.gov's public design language for presentation purposes only.

## Author

Isabela Barbosa — [LinkedIn](https://www.linkedin.com/in/irbarbosa) · [Portfolio](https://github.com/belabarbosa)
