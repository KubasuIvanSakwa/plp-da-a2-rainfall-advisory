# PLP Data Analysis Assignment 2: Rainfall Advisory

## Project Summary
This project cleans manually entered weather-station rainfall data, analyzes monthly and annual precipitation patterns across five Kenyan counties using NumPy, and exports a county-level planting window summary to `rainfall_summary.csv`.

## How to Run the Notebook
1. Clone this repository and install dependencies with `pip install -r requirements.txt`.
2. Open `rainfall_analysis.ipynb` in Jupyter Notebook or Google Colab.
3. Click **Restart & Run All** to clean the raw Machakos records, run the NumPy aggregations, and regenerate `rainfall_summary.csv`.

## Planting Advisory
- Farmers in Nairobi, Nakuru, Kisumu, and Mombasa should target the **April–May** long-rains window for primary planting, while Machakos farmers should plant during the **November–December** short rains.
- Kisumu supports year-round moisture with zero dry months (1,371 mm total), whereas Machakos (6 dry months) and Nairobi (4 dry months) require drought-resilient varieties and water harvesting.
- Machakos SMS advisories for April and September should be cross-checked locally because those two station readings were missing and imputed from the annual mean (68 mm).
