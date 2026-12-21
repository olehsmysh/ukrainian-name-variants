# Ukrainian name variants

[Українською](README.uk.md)

Variants (diminutives, colloquial, foreign and spelling forms) of 26 Ukrainian first names, with a notebook that clusters them and predicts the full name of an unseen variant.

<img src="clusters_guided.png" alt="Name clusters" width="650">

## Data

`names.csv`, UTF-8, one row per name:

| Column | Meaning |
|---|---|
| `name` | full name, lowercase |
| `variants` | comma-separated variants, lowercase |

- 26 names, 1051 unique variants
- 15 variants belong to several names, for example «ася» (аліса, анастасія, анна). This is intentional.

<img src="name_counts.png" alt="Number of variants per name" width="650">

**Source:** respondents submitted the variants through a form created by the author. The author compiled and cleaned the list.

## Notebook

`notebook.ipynb` loads the data from this repository. Run all cells; a GPU is not needed.

- **Prediction:** logistic regression on character n-grams returns the three most likely full names.
- **Clustering without labels:** spherical [e-means](https://arxiv.org/abs/2611.09501).
- **Guided clustering:** the same method on predictions of a model that did not see the variant. It uses labels, so it is not comparable with clustering without labels.

Scores are shown in the notebook, sections 5–7.

## Limitations

- The model always chooses one of the 26 names, even for a name outside the dataset.
- Variants that share few letters with the full name are hard to predict.

## License

Data (`names.csv`): CC BY 4.0, see `LICENSE-DATA`. Code: MIT, see `LICENSE`.

## Citation

Smysh, O. (2026). *Ukrainian name variants* (1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25494264
