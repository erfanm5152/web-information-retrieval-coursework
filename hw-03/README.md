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

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, pandas, transformers. HW3_dataset.zip supplies metadata, interaction history and held-out ratings.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
