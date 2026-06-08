# DecodeLabs_Task4

# Project 4: Data Visualization & Business Insights

# Project Overview
The goal of this project is to create visual representations of an e-commerce transaction dataset (`cleaned_dataset.csv`) to communicate key business insights clearly. By converting 1,200 raw data records into meaningful visual indicators, this project helps stakeholders track financial growth, optimize inventory stock, monitor delivery health, and analyze customer behavior patterns.

# Visualizations Included

We selected four essential charts, each serving a distinct business function:

1. **The Growth Tracker (Line Chart):** Maps out monthly total sales revenue to identify seasonal patterns and overall business growth direction over time.
2. **The Profit Leaderboard (Horizontal Bar Chart):** Ranks product categories based on their cumulative generated revenue to identify top-selling items.
3. **The Health Check (Donut Chart):** Breaks down the full distribution of order fulfillment statuses (Delivered, Shipped, Cancelled, Returned) to measure operational quality.
4. **The Customer Behavior Map (Scatter Plot):** Correlates the number of items in a cart against the final order price to understand customer purchasing habits.

# Rationale: Why These Charts?
Instead of creating dozens of charts that cause information overload, this selection follows the golden rules of visual storytelling:
* **Lines show change:** Dates represent continuous chronological flows. Connecting them with a line is the only way to track true momentum.
* **Bars show rank:** Products are separate distinct groups. Arranging horizontal bars from longest to shortest lets managers instantly spot underperforming inventory items.
* **Pies/Donuts show parts of a whole:** Your total orders represent 100% of your logistical distribution. A donut chart effortlessly shows what portion of that slice is secure revenue versus lost value.
* **Scatter plots show relationships:** Plotting dots along numerical X and Y axes exposes trends in customer spending behavior relative to quantity.

# Key Insights Discovered
* **Inventory Winners:** *Chairs* ($195,620) and *Printers* ($195,612) emerged as the top business earners, with *Laptops* trailing closely behind.
* **Marketing Diversification:** Customer referrals are evenly balanced across channels (Instagram, Facebook, Google, Email, and word-of-mouth), indicating strong multi-channel stability without relying dangerously on a single traffic source.

# Tech Stack & Requirements
This project uses **Python 3** and standard data science packages:
* [Pandas](https://pandas.pydata.org/) - For data manipulation and aggregation
* [Matplotlib](https://matplotlib.org/) - For baseline figures and canvas customization
* [Seaborn](https://seaborn.pydata.org/) - For professional styling, layout grids, and coloring palettes

# How to run this project

- Step 1: Download zip file from github.

- Step 2: Go to Google colab.

- Step 3: Move Dataset to drive and mount it.

- Step 4: Import the DecodeLabs Task4 file/Notebook.

- Step 5: Run the Notebook.

# Author

**Zulqarnain Talpur**

**Data Analytics Intern**

**DecodeLabs Industrial Training Program.**
