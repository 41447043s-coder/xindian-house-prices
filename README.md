# What makes a house in Xindian expensive?

DSCP final project (EDA) by 卓俊毅 41447043S, 林蘭英 41457025O.

We looked at 414 house sales in Xindian, New Taipei City (2012-2013) to see what changes the price: distance to the MRT, convenience stores, or house age. One odd sale (117.5) was removed, so the results use 413.

![Price and distance](images/4_distance_curve.png)

**Main results**
- The median price is 48.2 (10,000 NTD per ping) under 300 m from the MRT, and 22.6 over 2 km away.
- Stores look important, but mostly because areas near the MRT have more stores.
- A regression model has an average error of 5.8. Always guessing the average price gives 10.6.

**Files**
- `xindian_house_prices.ipynb`: the full notebook
- `index.html`: the GitHub page
- `notebook.html`: the notebook as a web page
- `requirements.txt`: the Python packages
- `data/`: the dataset
- `images/`: the charts

**Run it:** `pip install -r requirements.txt`, then open the notebook in Jupyter and run all cells.

**Data:** Yeh, I-C. (2018). *Real Estate Valuation* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5J30W (CC BY 4.0)
