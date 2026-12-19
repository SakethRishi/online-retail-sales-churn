# Online Retail: Sales & Churn Dashboard

**The UK brings in 84% of sales, and one in three customers has gone quiet.**

A Tableau dashboard for the Sales & Marketing manager of a UK online gift shop, with the data cleaned and the numbers checked in Python.

![Dashboard](images/dashboard.png)

## Questions and answers

| Question | Answer |
|---|---|
| Which countries bring in the most revenue? | The UK: £8.21M of £9.77M (84.0%) |
| Which products sell best? | Regency Cakestand (£164,762). The top line, DOTCOM POSTAGE (£206,245), is a shipping fee |
| When do sales peak? | November 2011: £1.46M, 37% more than October |
| How many customers have gone quiet? | 1,449 of 4,338 (33.40%) bought nothing in over 90 days |

## Recommendations

1. Send a win-back offer to the 1,449 quiet customers.
2. Plan stock and campaigns from August, before the autumn rise.
3. Test small campaigns in the Netherlands, Ireland, Germany and France.

## Files

| File | What it is |
|---|---|
| `Online_Retail_Sales_Churn_Dashboard.twbx` | Tableau dashboard, data included |
| `Online_Retail_Data_Pipeline.ipynb` | Cleaning and checks in pandas |
| `Online_Retail_Sales_Churn_Report.pdf` | Full report: definitions, checks, limits and AI log |

## How to run it

- **Dashboard:** download the `.twbx` file and open it in Tableau.
- **Notebook:** `pip install pandas openpyxl jupyter`, then run all cells. It downloads the raw data from UCI and writes the cleaned CSV to `data/clean/`.

## Good to know

- Revenue is net: cancelled orders are kept as minus amounts.
- "At risk" is a simple rule, not a prediction. The limit can be changed to 30, 60 or 90 days.
- The data covers one shop and about one year. About a quarter of the rows have no customer ID, so they are left out of the customer numbers.

## Data

[Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) by Daqing Chen, UCI Machine Learning Repository, licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cleaned for this project, as described in the report.

## About

By Saketh Rishi Nallagondla, for the course Data Visualization and Storytelling at SRH Fürth, 2026.
