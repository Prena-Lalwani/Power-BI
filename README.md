# 📊 Power BI Learning Journey — E-Commerce Analytics

An end-to-end Business Intelligence project built from scratch with **Power BI, DAX, Power Query (M), Python, and REST APIs** — covering data extraction, modeling, cleaning, and ML-powered Netflix-themed dashboards.

---

## 🗂️ Dashboards (Sequential)

The `.pbix` files are numbered in learning order — each builds on the previous one:

| # | File | Focus |
|---|------|-------|
| 01 | `01_Practice_Fundamentals.pbix` | First practice file — Power BI basics |
| 02 | `02_Ecommerce_Sales_Dashboard.pbix` | E-commerce sales dashboard |
| 03 | `03_Analytics_StarSchema_Dashboard.pbix` | Star-schema data model + analytics |
| 04 | `04_ML_Netflix_Dashboard.pbix` | Final ML-powered, Netflix-themed dashboard |

---

## 🧭 What This Project Covers

**Phase 1 — API Data Extraction.** Connected REST APIs (FakeStore, ReqRes, JSONPlaceholder) in Power Query: parsed JSON, expanded nested records/lists, handled auth headers.

**Phase 2 — Power Query Transformations.** Built core tables — `DimProduct`, `DimUser`, `FactOrderLines`, `DimDate` — with type setting and column renaming.

**Phase 3 — Pagination.** Wrote a custom M function (`fnGetPage`) using `List.Generate()` to loop paginated APIs dynamically, then combined and cleaned the pages.

**Phase 4 — Star Schema Modeling.** Designed a fact/dimension model with one-to-many relationships (`DimProducts`, `DimUsers`, `DimDate` → `FactOrderLines`).

**Phase 5 — DAX Measures.** Revenue (`SUMX` + `RELATED`), Total Orders, Total Customers, Products Sold, and Average Order Value (`DIVIDE`).

**Phase 6 — Python Data Cleaning.** Fixed messy data with pandas: name casing, email regex validation, multi-format dates, multi-currency → USD conversion, negative prices, whitespace, duplicates, and missing values.

**Phase 7 — Python Visuals (Netflix theme).** Sentiment analysis (TextBlob), anomaly detection (Matplotlib), revenue forecast (scikit-learn polynomial regression), word cloud (WordCloud), and category heatmap (Seaborn).

**Phase 8 — Dashboard Theme.** Netflix palette (`#E50914` red, `#141414` background) with KPI cards, forecast, sentiment, slicers, word cloud, heatmap, and anomaly visuals.

---

## 🛠️ Tools & Libraries

- **Power BI:** Power Query (M), DAX, Python visual integration, star-schema modeling
- **Python:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `textblob`, `wordcloud`

---

## 📚 Key Skills

- **BI:** star schema, fact vs. dimension tables, relationships, KPI design
- **Data Engineering:** REST APIs, JSON parsing, pagination, cleaning pipelines
- **Analytics & ML:** sentiment analysis, anomaly detection, regression forecasting, NLP
- **Design:** professional theming, color palettes, layout, slicers

---

## 📌 How to Run

1. Open the desired `.pbix` file in **Power BI Desktop**.
2. Install Python dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn textblob wordcloud
   python -m textblob.download_corpora
   ```
3. Set the Python path in Power BI: **File → Options → Python Scripting**.
4. Refresh data — all visuals will load.

---

*Built with ❤️ using Power BI + Python*
