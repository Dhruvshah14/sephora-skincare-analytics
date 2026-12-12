<div align="center">

# 🧴 Sephora Skincare Analytics
### What actually drives customer satisfaction? Price, popularity, or the product itself?

**1.09M reviews · 2,351 products · 3 datasets · 10 business questions · 100% BigQuery SQL**

[![Live Site](https://img.shields.io/badge/Live_Site-Visit-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ba777-a05-sephora-skincare.vercel.app/#home)
[![Tableau Dashboard](https://img.shields.io/badge/Tableau-Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/taaseen.islam/viz/BA777_A05_Sephora/Page1_Pricebrandandproductlabels)
[![Notebook](https://img.shields.io/badge/Notebook-View-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](./A05-Sephora-Skincare-Analytics.ipynb)

![BigQuery](https://img.shields.io/badge/Google_BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=databricks&logoColor=white)
![Google Cloud Storage](https://img.shields.io/badge/Cloud_Storage-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Colab](https://img.shields.io/badge/Colab_Enterprise-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

*Boston University Questrom · MSBA · BA777 (Fall 2026) · Team A05*

</div>

---

## 📌 TL;DR

Sephora shoppers lean on stars, favorites and price to pick skincare, and Sephora's merchandising teams use the same signals to decide what to stock and promote. **We tested whether those signals actually agree.** Mostly, they don't.

> **Popularity, price, and satisfaction tell different stories.** The most-favorited products rate only **0.018 stars** higher than the least-favorited. Expensive isn't consistently better. And the brands with the most reviews have **zero overlap** with the highest-rated brands.

---

## 🔑 Key Findings

| | Finding | The number |
|---|---|---|
| 🧪 | **Retinol is the only ingredient/claim linked to clearly higher ratings** (out of 16 keywords tested). "Clean" and "Vegan" labels do nothing. | **+0.146 stars** (4.384 vs 4.237) |
| 🏷️ | **Products on sale rate a third of a star lower.** Sephora discounts its weaker performers. | **−0.333 stars** (3.916 vs 4.249) |
| ❤️ | **Favorites ≠ satisfaction.** High- vs low-favorites products are almost identical. | **0.0181-star gap** |
| 💰 | **Price isn't a quality signal.** Cleansers improve with price; sunscreens get *worse*. | Sunscreen: **4.19 → 3.51** at $100+ |
| 🏆 | **Most-reviewed ≠ best-rated.** Top 10 by rating and top 10 by volume share no brands. | **0 / 10 overlap** |
| 📊 | **Reviews are concentrated.** A small set of products captures most of the conversation. | Top 20% of products → **72.4%** of reviews |
| ⭐ | **Stars and "would recommend" mostly agree**, but mismatches cluster in specific categories (e.g. 4-star non-recommends in Lip Balms). | No star level reaches 5% disagreement |
| ⚗️ | **Titanium dioxide dominates California chemical reports**, but brands on that list are rated no differently. | **71.4%** of products; 0.025-star rating gap |

### 💡 What Sephora should do
1. **Judge products within categories**, never across the whole catalog.
2. **Track engagement and satisfaction separately.** Favorites tell you what gets attention, ratings tell you who's happy.
3. **Use a falling rating as an early markdown signal**, and feature retinol products as a reliably well-rated group.
4. **Read the reviews where stars and recommendations conflict.** That's where the hidden complaints live.

---

## 📈 Dashboard

<table>
<tr>
<td width="50%"><b>Page 1: Price and promotions barely move ratings</b><br><a href="https://public.tableau.com/app/profile/taaseen.islam/viz/BA777_A05_Sephora/Page1_Pricebrandandproductlabels"><img src="https://public.tableau.com/static/images/BA/BA777_A05_Sephora/Page1_Pricebrandandproductlabels/1.png?v=3" alt="Dashboard page 1"></a></td>
<td width="50%"><b>Page 2: Attention isn't satisfaction</b><br><a href="https://public.tableau.com/app/profile/taaseen.islam/viz/BA777_A05_Sephora/Page1_Pricebrandandproductlabels"><img src="https://public.tableau.com/static/images/BA/BA777_A05_Sephora/Page2_Engagementandchemicals/1.png?v=2" alt="Dashboard page 2"></a></td>
</tr>
</table>

🌐 **Interactive front end:** [ba777-a05-sephora-skincare.vercel.app](https://ba777-a05-sephora-skincare.vercel.app/#home) lets stakeholders explore the data and ask questions about the findings in plain English.

---

## 🗂️ Data

| Source | Files | Rows | Grain | Join key |
|---|---|---|---|---|
| [Sephora Products & Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) (Kaggle, CC BY 4.0) | 5 review CSVs (~521 MB) | 1,094,411 | one review | `product_id` |
| ↳ same | `product_info.csv` | 8,494 | one product | `product_id` |
| [Chemicals in Cosmetics](https://data.ca.gov/dataset/chemicals-in-cosmetics) (California Dept. of Public Health) | `cscpopendata.csv` | 114,635 | one chemical per product | brand name |

> Raw data is **not** included in this repo (it's over GitHub's file size limit). Download it from the links above.

### Entity Relationship Diagram
<p align="center"><img src="assets/erd.png" alt="ERD" width="90%"></p>

---

## ⚙️ Pipeline

```mermaid
flowchart LR
    A[7 CSVs] -->|upload| B[(Cloud Storage)]
    B -->|LOAD DATA| C[(BigQuery raw tables)]
    C --> D[UNION ALL<br/>5 review files]
    D --> E[LEFT JOIN<br/>products on product_id]
    E --> F[LEFT JOIN<br/>chemicals on brand]
    F --> G[Clean & dedupe<br/>clean_merged]
    G --> H[10 SQL business questions]
    H --> I[Tableau dashboard]
    H --> J[Vercel front end]
```

**Built for trust, not just answers:**
- ✅ **Row counts verified after every join:** 1,094,411 → 1,094,411 → 1,094,411. Nothing lost, nothing duplicated.
- 🧹 **224 exact duplicate reviews removed**, leaving **1,094,187** clean reviews; all 2,351 products retained.
- 🚫 **No invented data:** real gaps (missing recommendations, skin type, helpfulness) kept as NULL and reported per question.
- ⚗️ **Chemicals file cleaned separately:** 7,683 skincare rows → 5,738 (one row per product–chemical pair) across 867 brands, with `ROW_NUMBER` dedup and a cross-check showing 0 mismatches against the merge.
- 📏 **Fair comparisons:** price tiers instead of raw averages (prices reach $1,900), products with 10+ reviews only, each product counted once where review volume would skew results, and sample sizes reported next to every percentage.
- 🧾 **Full cleaning log** documenting every rule, its SQL, its justification, and the rows it touched.

---

## ❓ The 10 Questions

Every question is framed for a specific stakeholder, with a stated hypothesis (H₀ / H₁) and a practical benchmark (0.1 stars, or 5 percentage points).

| # | Question | Stakeholder | Verdict |
|---|---|---|---|
| Q1 | Do ingredient or highlight keywords get higher ratings? | Merchandising, product marketing | Only **retinol** clears the bar |
| Q2 | Do products on sale get different ratings? | Pricing | **Yes**, −0.333 stars |
| Q3 | Within a category, do pricier products rate higher? | Category managers | **No consistent pattern** |
| Q4 | Are the top-rated brands the most-reviewed brands? | Brand partnerships | **No**, zero overlap |
| Q5 | Do exclusive / online-only / limited-edition labels rate higher? | Strategy | More engagement, **not** higher ratings |
| Q6 | Does satisfaction differ by skin type? | Marketing | Oily skin lowest in 7/12 categories, but gaps are small |
| Q7 | Do more-favorited products rate higher? *(+ category follow-up)* | Marketing | **No** overall; varies by category |
| Q8 | How often do stars and recommendations disagree? *(+ category follow-up)* | Customer experience | Rarely; hotspots identified |
| Q9 | Which chemicals are reported most in California? | Compliance | **Titanium dioxide**, by far |
| Q10 | Do brands on the California list rate differently? | Brand management | **No**, 0.025-star gap |

---

## 📁 Repository Structure

```
├── A05-Sephora-Skincare-Analytics.ipynb   # Full analysis: loading, merging, cleaning, Q1–Q10
├── assets/
│   └── erd.png                            # Entity relationship diagram
└── README.md
```

## ▶️ How to Run

1. Download the datasets from [Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) and [data.ca.gov](https://data.ca.gov/dataset/chemicals-in-cosmetics).
2. Upload the 7 CSVs to a Google Cloud Storage bucket.
3. Open the notebook in Google Colab / Colab Enterprise.
4. Replace the project ID (`ba777-team-project`) and bucket name with your own.
5. Run the sign-in cell, then run the notebook top to bottom. Every analysis cell is BigQuery SQL (`%%bigquery`).

---

## ⚠️ Limitations

- Findings are **descriptive associations, not causal effects**. Comparisons use practical benchmarks, not formal significance tests.
- **Favorites and review counts measure engagement, not sales.**
- Sale status is a **March 2023 snapshot**, while reviews span 2008–2023.
- Chemical matching is **by brand name**, so it can't confirm that a specific product contains a reported chemical, and a California report doesn't mean a product is unsafe.
- Reviews are self-selected, and some sub-groups (e.g. $100+ sunscreens, Shop by Concern) are small.

---

## 👥 Team A05

| Name |
|---|
| Taaseen Islam |
| **Dhruv Shah** |
| Malak Taoujni |
| Saleha Hassan Alvi |
| Caitlin Jeng |

📦 Official team repo (front end code + prompt log): [taaseen-Ty/ba777-a05-sephora-skincare](https://github.com/taaseen-Ty/ba777-a05-sephora-skincare)

---

<sub>
Data: nadyinky, <i>Sephora Products and Skincare Reviews</i> (Kaggle, CC BY 4.0) · California Dept. of Public Health, <i>Chemicals in Cosmetics</i> (data.ca.gov).
Academic project for BU Questrom BA777. Not affiliated with or endorsed by Sephora or any brand mentioned.
AI tools (Claude, ChatGPT) were used for review and editing, as disclosed in the notebook.
</sub>
