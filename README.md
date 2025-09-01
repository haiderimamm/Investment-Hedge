# Investment-Hedge
This project applies decision analytics and optimisation techniques to construct and evaluate investment portfolios using real data from the Australian Stock Exchange (ASX). The aim is to demonstrate the application of Linear Programming (LP), Integer Linear Programming (ILP), and Non-Linear Programming (NLP) 
🔹 Project Overview

Raw Data: Historical price and return data of selected ASX-listed companies (4 years).

Tools: Microsoft Excel (Solver add-in), with custom constraint modelling.

Techniques Applied:

LP Model: Maximise portfolio return subject to sector and risk category constraints.

ILP Model: Select a fixed number of assets (binary decisions), ensuring diversification across sectors and risk groups.

NLP Model: Apply Markowitz mean-variance optimisation with covariance matrix and risk caps.

🔹 Key Features

Built from scratch using raw ASX data, cleaned and transformed into return matrices.

Developed constraint-based models incorporating:

Risk categories (Low/Medium/High, based on standard deviation).

Sector diversification rules (ensuring exposure across industries).

Asset caps/floors to prevent concentration.

Produced comparative results across LP, ILP, and NLP, highlighting trade-offs between return maximisation, diversification, and risk control.

🔹 Results

LP: Balanced portfolio across 3–4 assets, achieving moderate returns with strong diversification.

ILP: 7-asset selection with strict sector/risk representation, delivering practical but slightly lower return.

NLP: Highest return (4.55%) by concentrating in one medium-risk asset (S11), but at the cost of diversification.

🔹 Insights & Recommendations

LP and ILP promote diversification and align with realistic portfolio construction principles.

NLP highlights the theoretical maximum return but demonstrates the risk of concentration when variance constraints are loose.

Recommendation: use an LP/NLP hybrid with stricter risk caps to balance risk and return.

🔹 Folder Contents

/data → Raw ASX stock price and returns dataset.

/models → Excel files with LP, ILP, NLP Solver setups.

/outputs → Screenshots and result tables (objective values, weights, sensitivity reports).

/report → Final write-up and PowerPoint slides summarising findings.

🔹 References

Markowitz, H. (1952). Portfolio Selection. The Journal of Finance, 7(1), 77–91.

CFA Institute (2022). Introduction to Risk and Return.

Bodie, Z., Kane, A., & Marcus, A. J. (2014). Investments. McGraw-Hill Education.
