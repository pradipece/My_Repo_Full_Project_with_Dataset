# Interactive Analytics Data Automation

An interactive data analytics portal built with Streamlit. Upload a CSV or Excel file and explore it in the browser: basic information, statistics, value distributions, grouping and aggregation, and interactive charts.

The app lives in [`Interactive_Analytics_Data_Automation/`](Interactive_Analytics_Data_Automation/).

## Project structure

```
Interactive_Analytics_Data_Automation/
├── app.py                # Streamlit app
├── Amazon_Dataset.xlsx   # Sample dataset to try the app with
├── README.md
└── Utilities/            # Screenshots used in this README
```

## Environment setup for the data analysis app

Import the necessary library

- `pandas` for the data analysis
- `plotly.express` for the data interactive visualizations
- `streamlit` for the web app interface

![images](Interactive_Analytics_Data_Automation/Utilities/img.png)

Install the dependencies (`openpyxl` is needed for reading `.xlsx` files):

```bash
pip install pandas plotly streamlit openpyxl
```

## How to run

```bash
cd Interactive_Analytics_Data_Automation
streamlit run app.py
```

Then open the URL Streamlit prints (usually http://localhost:8501) and upload a file, for example `Amazon_Dataset.xlsx`.

## Features

1. Web application in the browser tab
2. Use the streamlit Library
3. Upload Data file
4. Visualizations data
5. Statistical analysis
6. Basic information for the dataset
7. Quickly visualize the distribution of values within a column
8. Grouping data insights
9. Aggregation functions

    `Sum` `max` `min` `mean` etc

## Files system

- Excel file or CSV file

## Output

![img](Interactive_Analytics_Data_Automation/Utilities/img1.png)

![img.png](Interactive_Analytics_Data_Automation/Utilities/img2.png)

![img.png](Interactive_Analytics_Data_Automation/Utilities/img3.png)

![img.png](Interactive_Analytics_Data_Automation/Utilities/img4.png)
