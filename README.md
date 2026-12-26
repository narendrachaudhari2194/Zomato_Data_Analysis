# Zomato Data Analysis

## Project Overview
This project explores Zomato restaurant data using Python to understand restaurant types, customer votes, ratings, online-order availability, and approximate costs for two people. The analysis is performed in a Jupyter Notebook using data cleaning, exploratory data analysis (EDA), and visualizations.

## Dataset
The file `Zomato_Data.csv` contains 148 rows and 7 columns:

- `name` — restaurant name
- `online_order` — whether online ordering is available
- `book_table` — whether table booking is available
- `rate` — restaurant rating
- `votes` — number of votes
- `approx_cost(for two people)` — approximate cost for two people
- `listed_in(type)` — restaurant category/type

## Analysis Performed
- Imported the dataset using Pandas.
- Cleaned the `rate` column by converting ratings such as `4.1/5` into numeric values.
- Checked dataset information and missing values.
- Visualized the number of restaurants by type.
- Compared total votes across restaurant types.
- Identified the restaurant(s) with the highest vote count.
- Examined online-order availability.
- Visualized the distribution of restaurant ratings.
- Explored approximate costs for two people.
- Compared ratings for restaurants offering online orders and those that do not.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Files
```text
Zomato-Data-Analysis/
├── Zomata_Data_Analysis.ipynb
├── Zomato_Data.csv
└── README.md
```

## How to Run
1. Download or clone this repository.
2. Make sure Python is installed.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Keep `Zomato_Data.csv` in the same folder as the notebook.
5. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `Zomata_Data_Analysis.ipynb` and run the cells in order.

## Purpose
The project demonstrates practical data-analysis skills, including data cleaning, grouping and aggregation, exploratory analysis, and charting. The visualizations help explore patterns in restaurant ratings, votes, ordering options, and pricing.

## Author
Narendra Chaudhari
