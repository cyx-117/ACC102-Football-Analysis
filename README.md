# Football Market Value Analysis
## ACC102 Mini Assignment – Track 2: GitHub Data Analysis Project
**Module:** ACC102

---

## 1. Analytical Problem & Intended User
This project explores a business and finance-related analytical question:
**To what extent does player market value explain club market value in European professional football?**

It addresses three clear sub-questions:
1. What is the correlation between a club’s total market value and its total player market value?
2. How do the top 10 clubs compare in terms of club valuation and player investment?
3. How is top talent distributed across clubs, and what does the player value contribution ratio reveal about club efficiency and business models?

**Intended User:**
Football finance analysts, sports business researchers, club strategy teams.

---

## 2. Dataset Information
### Data Source
- Source: Kaggle
-  https://www.kaggle.com/datasets/yasseralansaryy/most-valuable-teams-and-players
- Date Accessed: April 2026
- Format: CSV (cleaned and structured for educational analysis)

### Datasets Included
1. `merged_club_summary.csv`
   - Club name
   - Club market value (€M)
   - Total player market value (€M)

2. `players_with_team_data.csv`
   - Player name
   - Player market value (€M)
   - Club affiliation
   - Position

### Business Relevance
This dataset reflects real-world asset valuation in the sports industry and is strongly aligned with the accounting, finance, and business analysis context required by ACC102.

---

## 3. Python Workflow & Technical Implementation
The project uses a complete, reproducible analytical workflow:

1. **Data Loading**
   Import datasets using `pandas` and inspect structure and quality.

2. **Data Cleaning & Preparation**
   - Handle missing values
   - Remove invalid or duplicate entries
   - Standardize numerical formats

3. **Data Transformation & Analysis**
   - Compute correlation coefficients
   - Filter top 10 clubs and top 15 players
   - Calculate **Player Value Contribution Ratio**
     = (Total Player Value / Club Market Value) × 100%

4. **Visualisation**
   Generate four professional, clearly labelled charts using `matplotlib`:
   - Scatter plot with trend line
   - Grouped bar chart
   - Horizontal bar chart (colour-coded by club with legend)
   - Dual-axis efficiency chart

5. **Insight & Interpretation**
   Translate statistical results into business and financial insights about club strategy.

### Libraries Used
- `pandas`
- `numpy`
- `matplotlib`

---

## 4. Key Visualisations & Outputs
All outputs are high-resolution, professionally formatted, and reproducible.

1. **correlation_scatter_optimized.png**
   Scatter plot showing the relationship between club value and player value with a trend line and correlation coefficient.

2. **top10_club_value_optimized.png**
   Grouped bar chart comparing club market value and total player value for the top 10 clubs.

3. **top15_player_value_optimized.png**
   Horizontal bar chart of the 15 most valuable players, colour-coded by club with a complete legend.

4. **club_efficiency_optimized.png**
   Dual-axis chart comparing club market value and player value contribution ratio to identify business model differences.

---

## 5. Key Insights
1. **Strong Positive Correlation**
   Club market value and player value show a strong positive correlation (≈ 0.8), meaning player talent is a primary driver of valuation.

2. **Financial Concentration**
   Top clubs dominate both valuations, indicating high financial inequality across European leagues.

3. **Divergent Business Models**
   Some clubs rely heavily on player value while others maintain high valuations through brand, history, and commercial revenue.

4. **Talent Concentration**
   The most valuable players are concentrated in a small number of elite clubs, reinforcing competitive and financial advantages.

---

## 6. How to Run This Project
1. Clone or download this repository.
2. Ensure all datasets and the notebook are in the same folder.
3. Open `football_analysis.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells sequentially.
5. All charts will be generated and saved automatically.

---

## 7. Limitations & Improvements
### Limitations
- Cross-sectional data only; no time-series analysis.
- No financial data such as revenue, wages, debt, or profitability.
- Does not account for league, economic, or regulatory factors.

### Future Improvements
- Add multi-year data for dynamic analysis.
- Include financial ratios including ROS, ROE, and wage-to-revenue.
- Develop an interactive tool using Streamlit.
- Use regression modelling to quantify valuation drivers.
  
---

## 8. AI Disclosure
- AI Tool: Doubao
- Purpose: Assisted with code structuring, visual formatting, and README writing.