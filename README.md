# Advanced Big Data and Data Mining (MSCS-634-B01) - Lab 6
## Association Rule Mining Techniques using Apriori and FP-Growth

### Overview
This project explores market basket analysis techniques using association rule mining algorithms on transactional retail data from the UCI Machine Learning Repository. It implements and compares the **Apriori** and **FP-Growth** algorithms using Python, Pandas, Mlxtend, and Seaborn.

### Key Analysis & Visualizations
1. **Data Preprocessing & EDA:** Cleaned transactional records by stripping invalid values, filtering cancellations, and visualizing item frequency distributions and item co-occurrence heatmaps using Seaborn.
2. **Frequent Itemset Mining:** Extracted frequent itemsets using identical support thresholds ($min\_support = 0.02$).
3. **Association Rule Generation:** Identified high-confidence and high-lift relationships ($min\_confidence = 0.3$) and plotted rule relationships using Seaborn scatter plots.
4. **Comparative Analysis:** Evaluated computational efficiency and tree-based optimization advantages between algorithms.

### Key Insights
* **FP-Growth Execution Advantage:** FP-Growth executed substantially faster than Apriori due to its compact memory representation (FP-Tree) and avoidance of combinatorial candidate generation steps.
* **Actionable Retail Rules:** Strong cross-purchase associations were discovered among color variants of tableware and storage accessories, suggesting prime candidates for product bundling and recommendation algorithms.

### Repository Structure
* `association_rule_mining.ipynb` - Complete Jupyter Notebook containing data pipeline, algorithm implementations, code explanations, and Seaborn visualizations.
* `README.md` - Lab project summary and technical breakdown.