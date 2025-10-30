#  Global Gold Market Analysis

![Project Cover](images/cover.png)

##  Project Overview
This project investigates the **factors influencing global gold prices** and explores the reasons behind recent surges.  
Using **data-driven storytelling**, it tests popular hypotheses and identifies statistical relationships that may explain global market behavior.

The final insights are presented through an **interactive Tableau dashboard** and supported by **multi-linear regression analysis** in Python.

---

##  Tools used
- **Python** (pandas, numpy, statsmodels, matplotlib,yfinance,fredapi)
- **Tableau** for data visualization and data driven story-telling
- **Jupyter Notebook** for analysis and documentation
- **Excel / CSV** for data preparation

---

##  Methodology
1. **Data Collection:**  
   Gold price data and related economic indicators (USD index, inflation rate, volatility index.) gathered from public financial sources,
   using yfinance and fredapi API
3. **Data Cleaning:**  
   Missing values handled, data normalized, and structured for analysis.
4. **Exploratory Data Analysis (EDA):**  
   Identified key correlations, trends, and anomalies.
5. **Statistical Modeling:**  
   Built a **multiple linear regression model** using `statsmodels.api` to understand variable relationships.
6. **Visualization & Storytelling:**  
   Created a **Tableau dashboard** for visually engaging data-driven storytelling.

---


##  Tableau Dashboard
[🔗 View the interactive dashboard on Tableau Public](https://public.tableau.com/views/GlobalGoldMarketAnalysisDemandDriversTableauDashboard/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)  


---

##  Repository Structure

Global-Gold-Market-Analysis/
│
├── Data/ # Raw and cleaned datasets
├── notebooks/ # jupyter notebook of multi-linear regression model
├── Tableau-Dashboard/ # Tableau workbook (.twbx)
├── Images/ # Cover image + dashboard screenshots
├── README.md
├── LICENSE
└── .gitignore

---


---

##  Key Insights
- **USD Index** and **Inflation Rate** strongly influence gold prices.  
- Periods of **economic uncertainty** show a surge in gold demand.  
- Regression model achieved an **R² ≈ 0.8**, indicating strong explanatory power.

---

##  Future Enhancements
- Add **time-series analysis** (VAG) **time-series forecasting** (ARIMA / Prophet models)   
- Automate **data updates** for continuous insights  

---

## 👤 Author
**Ishaq Ahmed (Data Analyst)**  
📧 Contact: ishaqahmed5481@gmail.com
🔗 [LinkedIn](www.linkedin.com/in/ishaq-ahmed-277966382) | [Tableau Public](https://public.tableau.com/app/profile/ishaq5481)

---

##  License
This project is licensed under the **MIT License**.
