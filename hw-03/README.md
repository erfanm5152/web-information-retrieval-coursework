# Book recommendation

## Problem

Generate and evaluate personalized book rankings from item attributes and past interactions.

## Approach

Build content profiles from title vectors and metadata. Compare user- and item-based collaborative filtering using cosine or Pearson similarity and rank the predicted ratings.

```mermaid
flowchart LR
    A["Build a user-item matrix"]
    B["Generate content or neighbor-based scores"]
    C["Rank unread items"]
    D["Compare against held-out interactions"]
    A --> B --> C --> D
```

### Experimental design

The content model builds a user profile from items in the interaction history and item features. Collaborative methods use a rating matrix and estimate missing interactions from similar users or similar items. Read the metrics with the held-out user set and neighbor count from the notebook. P@5 and nDCG@10 answer different questions about the first few recommendations.

![Illustration comparing item content, similar users, and similar items](recommendation-methods.png)

## Results and examples

The archived results compare precision, Spearman correlation and nDCG. Report the selected neighborhood or weighting with each setting.

### Reading the recorded top-ten scores

![P at 10 and nDCG at 10 for weighted content and both Pearson recommenders](recommendation-top-ten.png)

| Saved setting | P@10 | nDCG@10 |
| --- | ---: | ---: |
| Weighted content profile | 0.0144 | 0.0138 |
| User-based Pearson, 100 neighbors | 0.0018 | 0.0015 |
| Item-based Pearson, 100 neighbors | 0.0030 | 0.0034 |

Each row uses the notebook's held-out interaction dictionary. P@10 measures the density of relevant items among the first ten positions. nDCG@10 rewards placing relevant items earlier. The weighted content run leads these three saved configurations on both metrics. The scores describe this evaluation setup and are small in absolute terms.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, pandas, transformers. HW3_dataset.zip supplies metadata, interaction history and held-out ratings.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)

### Synthetic recommendation ranking

Suppose two invented readers have rated the same items A and B. For reader A, a ranked list of ten unseen items has one relevant item at rank two. Precision at 10 is 1/10 = 0.1. With binary relevance and only one relevant item, nDCG at 10 is 1/log₂(3) ≈ 0.631. Reordering the hit to rank one keeps precision fixed and raises nDCG to 1. This example uses no recorded user identifiers or ratings.
