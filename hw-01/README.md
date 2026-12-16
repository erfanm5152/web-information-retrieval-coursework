# Classical passage ranking

## Problem

Rank answer passages for a query and compare exact term matching with probabilistic language models.

## Approach

Build a BM25 index and unigram and bigram language models. Use judged validation queries to choose parameters, then compute ranked lists for the test queries.

```mermaid
flowchart LR
    A["Read passages and judgments"]
    B["Normalize and index text"]
    C["Tune on validation"]
    D["Evaluate rankings on test"]
    A --> B --> C --> D
```

### Experimental design

BM25 combines term frequency, inverse document frequency and passage length normalization. The language models score how likely each passage makes the query, using unigram or bigram context. The validation plots are for parameter selection. The final comparison uses the test judgments. MRR emphasizes the first relevant passage, while MAP reflects relevant passages across the ranked list.

![Illustration of the candidate passage scoring methods](classical-ranking-methods.png)

## Results and examples

The submitted BM25, unigram, bigram and combined comparison plots are included. Precision at k, MAP and MRR describe different aspects of retrieval.

### Replayed retrieval example

With an empty stopword list and identity stemming for the toy input, the submitted BM25 class returned A (“graph search graph”, score 0.5305) and B (“graph algorithms”, score 0.4333) for the query “graph”. The unrelated passage C (“marine data”) fell outside the result set.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, NumPy, pandas. Use the train, validation and test JSON files from IR-03-1-HW1-Data.zip.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
