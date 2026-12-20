# GlowMatch ✨ — Skincare Recommendations by Skin Type

ML-powered skincare recommender: shoppers get products that people with **their skin type** were least likely to be disappointed by, plus explicit warnings where skin type truly matters. Brands get insight into **who** dislikes their products and **why**.

Built on **1.09M Sephora skincare reviews** of **2,351 products** from **142 brands**.

## Headline results (evaluated on future reviews the model never saw)

| | Ranking by past rating | **GlowMatch** |
|---|---|---|
| Ranking quality (Spearman, per skin type) | 0.12 – 0.20 | **0.43 – 0.56** |
| % of shoppers disappointed by the top-10 picks | 4.3 – 7.0% | **1.8 – 4.1%** |
| Review-level ROC AUC | 0.707 | **0.721** |

The average product disappoints 7–8% of shoppers, so GlowMatch's top picks cut disappointment by **2–4×**.

## What I learned
- **Product quality dominates.** Average ratings barely differ by skin type; only ~5% of products differ by ≥0.5 stars.
- **But where skin type matters, it matters a lot.** Strict testing (FDR 5%) found 3 robust warnings, e.g. Murad's *Oil & Pore Control Mattifier SPF 45* disappoints **43%** of oily-skin reviewers vs **13%** of others, so it underperforms with its own target audience.
- **Complaints are skin-specific.** Oily reviewers' bad reviews over-mention *oiliness / slick / mattifying*; dry reviewers' over-mention *eczema / rosacea / flaky*.
- **Price doesn't buy satisfaction:** ~4.3 stars from under $20 to $100+.
- **Evaluation matters.** My first model (AUC 0.545) lost to a simple baseline because training and test features were computed differently. Rebuilding every feature from strictly-past data fixed it.

## Method
1. **EDA** ([01_eda.ipynb](notebooks/01_eda.ipynb)): cleaning, skin-type rating gaps, complaint analysis
2. **Disappointment-risk model** ([02_risk_model.ipynb](notebooks/02_risk_model.ipynb))
   - Target: 1–2 star review (10.4% of reviews)
   - Features: skin profile, category, price, 33 ingredient/claim flags (salicylic acid, fragrance, "Good for: Oiliness"…), and smoothed strictly-past disappointment rates per product × skin type / tone
   - LightGBM with a time-based split (oldest 70% train, 15% validation, newest 15% test)
   - Evaluated at review level and as a product ranking frozen at a cutoff date
   - Skin-type warnings: two-proportion z-test + Benjamini-Hochberg correction, validated on later reviews

**Tools:** Python, pandas, LightGBM, scikit-learn, SciPy, Matplotlib, Google Colab

## Roadmap
- [x] Phase 1: data exploration
- [x] Phase 2: disappointment-risk model + skin-type warnings
- [ ] Phase 3: review NLP + "Ask GlowMatch" chatbot (LangChain + Gemini RAG)
- [ ] Phase 4: brand marketing dashboard (customer segments, complaint themes)
- [ ] Phase 5: Streamlit web app

## Data
[Sephora Products and Skincare Reviews](https://www.kaggle.com/) (Kaggle, scraped March 2023). Not included in this repo.
