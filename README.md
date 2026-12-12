# Customer Segmentation with K-Means

## Project Overview

This project applies **K-Means Clustering** to a marketing campaign
dataset to group customers based on their demographic information and
purchasing behaviour. The goal is to understand the characteristics of
each customer segment and examine how the segments respond to marketing
campaigns.

The project follows an end-to-end workflow, from data exploration and
preprocessing to clustering, evaluation, visualization, and business
interpretation.

## Objectives

-   Explore and clean the marketing campaign dataset.
-   Prepare meaningful customer features for clustering.
-   Determine a suitable number of clusters (`K`).
-   Implement K-Means step by step and compare it with Scikit-learn.
-   Evaluate and visualize the resulting customer segments.
-   Analyze campaign response and purchasing behaviour across segments.

## Dataset

The notebook reads the dataset from:

`marketing_campaign.csv`

The dataset contains customer demographics, income, household
information, purchase history, product spending, shopping channels, and
campaign response information.

The original dataset contains **2,240 rows and 30 columns**.

> Place `marketing_campaign.csv` in the same directory as the notebook
> before running it. The file is not included in this repository unless
> added separately.

## Tools and Libraries

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Scikit-learn
-   Plotly
-   ipywidgets

## Project Workflow

### 1. Data Loading

-   Import the required Python libraries.
-   Load the tab-separated dataset using Pandas.
-   Create an `Age` feature from `Year_Birth`.
-   Fill missing `Income` values using the median.

### 2. Exploratory Data Analysis and Cleaning

-   Inspect the dataset and missing values.
-   Explore feature distributions using histograms.
-   Identify potential outliers using boxplots.
-   Filter unrealistic age and income values.
-   Examine total spending across product categories.

### 3. Feature Engineering and Scaling

Create two combined features:

-   `Children`: the sum of `Kidhome` and `Teenhome`.
-   `Spending`: the total amount spent across the product spending
    columns.

The clustering model uses these features:

-   Age
-   Income
-   Children
-   Recency
-   Spending
-   NumDealsPurchases
-   NumWebPurchases
-   NumCatalogPurchases
-   NumStorePurchases
-   NumWebVisitsMonth

Campaign acceptance columns and `Response` are excluded from model
training so they can be used later to analyze and compare the resulting
segments.

The selected features are standardized using `StandardScaler`.

### 4. Choosing the Number of Clusters

The notebook explores different values of `K` using:

-   **Elbow Method:** examines how inertia changes as the number of
    clusters increases.
-   **Silhouette Score:** evaluates how well-separated the clusters are.

The notebook uses three clusters for the customer segmentation analysis.

### 5. K-Means Implementation

K-Means is implemented from scratch to demonstrate its main steps:

1.  Initialize cluster centroids.
2.  Assign each customer to the nearest centroid.
3.  Recalculate centroids using the mean of assigned points.
4.  Repeat until the centroids converge or the iteration limit is
    reached.

The implementation is run multiple times with different starting points,
and the run with the lowest inertia is selected.

### 6. Model Comparison and Visualization

The custom implementation is compared with Scikit-learn's K-Means using:

-   Inertia
-   Adjusted Rand Index

PCA is used to project the feature data into two dimensions for
visualization. Interactive Plotly charts and an iteration animation help
illustrate how centroids and cluster assignments change.

An interactive control also allows users to experiment with different
values of `K`.

### 7. Customer Segment Profiling

After clustering, the notebook analyzes the segments using:

-   Customer counts and segment sizes
-   Average demographic and purchasing features
-   Campaign response rates
-   Spending by product category
-   Purchases by sales channel
-   Acceptance of previous campaigns
-   Feature heatmaps
-   Three-dimensional customer visualization

The segments are ordered by average income and given descriptive labels:

-   **Budget**
-   **Middle**
-   **Premium**

These labels are descriptive interpretations of the groups, not
predefined target labels used to train the model.

## How to Run

1.  Download or clone this project.

2.  Place `marketing_campaign.csv` in the project folder.

3.  Install the required libraries:

    ``` bash
    pip install numpy pandas matplotlib scikit-learn plotly ipywidgets jupyter
    ```

4.  Open the notebook:

    ``` bash
    jupyter notebook clustering_marketing_campaign_v3.ipynb
    ```

5.  Run all cells in order to generate the analysis and interactive
    visualizations.

## Notes

-   The clustering result depends on feature selection, scaling, and
    centroid initialization.
-   Silhouette Score and inertia should be interpreted together with the
    visualizations and business context.
-   PCA is used for visualization; clustering is performed on the
    standardized feature set.
-   Differences in historical campaign response between segments are
    descriptive findings and do not, by themselves, prove that a future
    marketing strategy will cause a higher response rate.

## Project Structure

``` text
project/
├── clustering_marketing_campaign_v3.ipynb
├── marketing_campaign.csv
└── README.md
```

## Conclusion

This project demonstrates how unsupervised learning can be used to
discover customer groups from demographic and purchasing data. By
profiling the resulting clusters and comparing their campaign responses
and shopping behaviour, the analysis provides insights that can support
more targeted marketing decisions.
