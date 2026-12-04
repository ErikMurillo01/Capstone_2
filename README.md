# EmporiUm Sales Analysis

A retail sales analysis capstone comparing EmporiUm store performance in Massachusetts and Connecticut. The project uses Python in a Jupyter notebook to examine sales from January 2022 through December 2025, identify trends by territory, store, and product category, and turn the results into a practical marketing recommendation.

## Project overview

The analysis starts with 335,129 sales records and combines transaction data with store, product, category, and Rewards customer information. It focuses on the Massachusetts and Connecticut territories and addresses six business questions:

1. What stores and locations make up each territory?
2. How did monthly sales change in each state?
3. Which stores generated the most sales within each state?
4. Which matched Rewards customers spent the most in each state?
5. How did monthly sales and sales-record counts vary by product category?
6. Which product categories and periods could guide future marketing?

## Data and approach

The repository contains the transaction and lookup files used by the notebook. The analysis parses transaction dates, filters store records to Massachusetts and Connecticut, joins sales to store locations and product categories, and summarizes revenue and sales-record counts. It ranks stores within each state and matches recorded Rewards IDs to customer IDs for the Rewards analysis.

| File | Description |
| --- | --- |
| `StoreSales.csv` | Transaction date, store, product, Rewards ID, and sale amount |
| `StoreDetail.csv` | Store location, state, and territory information |
| `Products.csv` | Product names and category identifiers |
| `ProductCategories.csv` | Category and subcategory names |
| `customer_list.csv` | Customer lookup used to match Rewards IDs |
| `Murillo_sales_analysis.ipynb` | Data preparation, analysis, tables, charts, and recommendations |

## Key findings

| Measure | Massachusetts | Connecticut |
| --- | ---: | ---: |
| Total sales | $5,733,256.27 | $2,392,222.44 |
| Stores in territory | 18 | 8 |
| Average sales per store | $318,514.24 | $299,027.81 |
| Highest-sales month | October 2025: $277,382.19 | October 2025: $115,828.46 |
| Top store | Worcester (Store 817): $602,183.44 | New London (Store 870): $331,116.76 |

Technology & Accessories generated the most category revenue in both states. Textbooks ranked second. Massachusetts had higher sales than Connecticut in every product category. Across the two territories, Technology & Accessories generated $5,767,761.65 in sales; Textbooks generated $1,407,379.49.

Among sales records with a Rewards ID, the average sale amount was $140.44, compared with $136.40 for records without a recorded Rewards ID. This is a descriptive comparison and does not establish that Rewards membership caused the difference.

## Recommendation

Prioritize measured promotions for Technology & Accessories in both territories, with Textbooks as a secondary campaign. October 2025 was the strongest observed month in each state, so it is a useful period to investigate. Because the data shows one October peak year, compare other years and test promotions by state and store before treating October as a recurring seasonal opportunity.

## Tools

- Python
- Jupyter Notebook
- pandas for cleaning, joins, grouping, and ranking
- Matplotlib for sales visualizations

## Run the analysis

1. Download or clone this repository.
2. Keep the CSV files in the same folder as the notebook.
3. Open `Murillo_sales_analysis.ipynb` in Jupyter and run the cells from top to bottom.

The notebook uses `pandas` and `matplotlib`.

## Project walkthrough

[Watch the 10-minute project presentation](https://yearuptemp-my.sharepoint.com/:v:/g/personal/emurillo_my_yearupunited_org/IQC5ZTaS8SbpQbbB9UxWqRn-Ab64-dbQAWYhurg-T5DnE-M)

## Scope and interpretation

Findings describe the sales records for these two territories during January 2022–December 2025. The October 2025 high is specific to the period analyzed and should be checked against additional years before being used as a recurring seasonal forecast. The Rewards analysis uses sales records with a recorded ID and customer IDs that could be matched to the customer lookup.
