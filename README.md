# Sales & Inventory Analytics Dashboard

A responsive, interactive web dashboard built with Python to visualize sales performance and inventory trends. This tool empowers managers to track Key Performance Indicators (KPIs) and analyze data through dynamic charts.

## Overview
In data-driven environments, static Excel reports are often insufficient. This project converts raw sales data into actionable insights using a web interface.
**Key Features:**
* **Real-time Filtering:** Sidebar controls to filter data by specific products.
* **KPI Monitoring:** Instant calculation of Total Revenue, Units Sold, and Average Price.
* **Interactive Visualization:** Dynamic Bar and Line charts powered by Plotly.
* **Raw Data Access:** Option to view and inspect the underlying dataset.

## 🛠 Tech Stack
* **Python 3.x**
* **Streamlit:** For rapid web application development.
* **Plotly Express:** For creating interactive, high-quality graphs.
* **Pandas & NumPy:** For data generation and manipulation.

## How to Run
Unlike standard scripts, Streamlit apps are run via the terminal.

1.  **Clone the repository**:
    ```bash
    git clone [https://github.com/your-username/sales-analytics-dashboard.git](https://github.com/your-username/sales-analytics-dashboard.git)
    ```

2.  **Install dependencies**:
    ```bash
    pip install streamlit plotly pandas
    ```

3.  **Launch the dashboard**:
    ```bash
    streamlit run dashboard.py
    ```

4.  **View**:
    The dashboard will automatically open in your default web browser (usually at `http://localhost:8501`).

## Future Improvements
* Connect to a live database (SQL/PostgreSQL) instead of mock data.
* Add user authentication (Login page).
* Implement forecasting algorithms to predict future sales.

---
*Created by Gal Shalom*
