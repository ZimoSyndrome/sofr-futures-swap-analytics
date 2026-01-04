# SOFR Futures & Quantitative Swap Analytics
This project implements a quantitative engine for constructing implied forward term structures and valuing interest rate derivatives. It bridges modern **SOFR monitoring** (using 2025 futures data) with historical **Swap Valuation** (using 2010 LIBOR data) to demonstrate rigorous curve construction and pricing methodologies.
## 📄 Project Resources
- **Full Technical Report:** [View PDF Report](./sofr_report.pdf)
- **Modelling Engine:** [Excel & VBA Model](./Model.xlsm) *(Requires Macros Enabled)*
## 🧠 Core Analysis Modules
### Part 1: SOFR Term Structure & Deferred FRAs (2025 Data)
**Objective:** Construct implied forward curves from 3-Month SOFR Futures to price deferred Forward Rate Agreements (FRAs).
- **Data Source:** CME 3-Month SOFR Futures (Oct 2025 Reference).
- **Implied Term Structure:** Extracted forward rates revealing a "tick-shaped" curve—pricing in near-term Fed cuts followed by long-term normalization to neutral rates (~4%).
- **FRA Pricing:**
  - **Fixed Tenor (n):** Pricing 3m, 6m, 9m, 12m FRAs across varied start dates.
  - **Fixed Start (l):** Analysis of term premia and slope evolution.
  - **Key Finding:** Identified a consistent market trough in mid-2026, aligning with consensus on the end of the easing cycle.
### Part 2: Interest Rate Swap (IRS) Valuation (2010 Historical Study)
**Objective:** Track the PnL and valuation of a 1-Year USD LIBOR Swap throughout the volatile post-crisis year of 2010.
- **Yield Curve Construction:** Bootstrapped USD LIBOR curves (Jan–Dec 2010) showing the transition from flat post-crisis rates to steeper recovery expectation curves.
- **Swap Rate Cycle:** Analyzed the "valley-hump-valley" behavior of 1-year swap rates, correlated with US GDP announcements and the Fed's QE2 implementation.
- **Valuation Tracking:** Modeled the Mark-to-Market (MtM) value of a fixed-receiver swap, demonstrating the inverse relationship between swap value and widely fluctuating market rates.
## 🛠 Tech Stack
- **Quantitative Logic:** VBA (Visual Basic for Applications)
- **Data Visualization:** Excel
## 🚀 How to Run
1. Download `Model.xlsm`.
2. Enable Macros to allow the bootstrapping and interpolation algorithms to execute.
3. Review the "Dashboard" tab for curve visualizations corresponding to the report figures.
## ⚠️ Disclaimer
This project is for academic and portfolio demonstration purposes.