# Classification of claims from X (formerly Twitter) according to their relationship to science

Machine Learning project, HAI817 (2025/2026), Université de Montpellier.

Group 28: CHATAIGNIER Thomas, DOUVILLE DE FRANSSU Pascal, TARNAUD Maïwenn, SYLLA Assane, KRAJCOVIC Medhi.

## Contents

| File | Description |
|---|---|
| `Sci_tweet.ipynb` | Main notebook: data analysis, cleaning, vectorization, classifier comparison, hyperparameter optimization |
| `scitweets_export.tsv` | Original SciTweets data (1140 tweets) |
| `scitweets_balanced_multilabel.tsv` | Augmented dataset (1532 tweets), balanced with synthetic tweets (see the "Note on AI" cell in the notebook) |
| `requirements.txt` | Python libraries used by the notebook |

## Tasks

1. Science-related vs not science-related (SCI vs NON-SCI)
2. {CLAIM, REF} vs {CONTEXT}
3. {CLAIM} vs {REF} vs {CONTEXT}

## Running the notebook

The notebook was written for Google Colab. The first cells mount Google Drive and move to the folder that holds the data:

```python
my_local_drive = '/content/drive/My Drive/Colab Notebooks/TP09022026ML'
```

Change this path to the folder where you put the two `.tsv` files. To run it locally instead, skip the Google Drive cells and run the notebook from the repository folder.

Install the dependencies with:

```bash
pip install -r requirements.txt
```

## Data

The original data come from the SciTweets dataset:

Hafid, S., Schellhammer, S., Bringay, S., Todorov, K., Dietze, S. (2022). *SciTweets: A Dataset and Annotation Framework for Detecting Scientific Online Discourse*. CIKM 2022. https://arxiv.org/abs/2206.07360. Data: https://doi.org/10.7802/2434
