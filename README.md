# Customer Segmentation (K-Means)

Course exercise from the ITI Business Intelligence track: grouping **200 mall customers** into **5 segments** by annual income and spending score.

## The five segments

| Segment | Customers | Average income | Average spending score | Possible action |
|---|:---:|:---:|:---:|---|
| Average income, average spending | 81 | $55K | 50 | Regular offers |
| High income, high spending | 39 | $87K | 82 | Loyalty and premium products |
| High income, low spending | 35 | $88K | 17 | Find out what is missing for them |
| Low income, low spending | 23 | $26K | 21 | Low-cost promotions |
| Low income, high spending | 22 | $26K | 79 | Value bundles |

## Steps

1. Explore the data: gender, age, income and spending score.
2. Scale income and spending score with `StandardScaler`.
3. Fit K-Means with 5 clusters.
4. Compare 2 to 10 clusters with the elbow method.
5. Plot the clusters and their centers, with and without scaling.

Age and gender are explored but not used in the clustering.

## Files

- `Customer Segmentation using K-Means Clustering.ipynb`
- `Mall_Customers.csv`: public Mall Customers dataset

**Tools:** Python · pandas · scikit-learn · matplotlib · seaborn
