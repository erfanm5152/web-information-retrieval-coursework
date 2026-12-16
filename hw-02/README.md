# Dense semantic answer retrieval

## Problem

Retrieve relevant answers even when queries and answers use different words.

## Approach

Compare unweighted and weighted static vectors, then train a two-branch neural scorer with sampled negatives. A second pipeline shortlists results before re-ranking with the learned model.

```mermaid
flowchart LR
    A["Prepare question-answer pairs"]
    B["Embed queries and answers"]
    C["Rank directly or retrieve then rerank"]
    D["Compare on labeled pairs"]
    A --> B --> C --> D
```

## Results and examples

Compare MRR, MAP and precision at 5 and 10 for the static, learned and two-stage variants.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

PyTorch, transformers, NumPy, pandas. The course dataset.zip supplies answers plus labeled questions and judgments.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
