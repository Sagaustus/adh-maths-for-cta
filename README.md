<!-- BEGIN GENERATED -->
# Mathematics for Humanities Scholars Doing CTA

The mathematics behind computational text analysis, for scholars who have
forgotten everything past primary school. Companion to **Computational Text
Analysis for African Digital Humanities**: every concept is built by hand in
a few lines, then shown in the notebook from that course where you already
ran it without knowing what it was called.

## Using them

Each notebook is self-contained — open any one without having run the others.

**In Google Colab:** click the badge at the top of a notebook and run the
first cell. It downloads the corpora it needs from CourseHub — no upload,
no login. If that server is unreachable it falls back to asking you to
upload them from this pack's `data/` folder.

**Locally:** put the notebook in the same folder as the CSVs and run it.
Needs `pandas`, `numpy`, `matplotlib`, `scipy`, `scikit-learn`, `statsmodels`.

**Inside CourseHub:** every notebook is also the 📓 Lab Notebook tab on its
lesson, next to the quiz. Nothing to install and no upload step.

## Data

The same corpora as the text-analysis course, so the numbers in these lessons
are the numbers you have already seen. Nothing here is a toy dataset.

| File | What it is |
|---|---|
| `masakhanews.csv` |  |
| `colonial_texts.csv` |  |

## The notebooks

| # | Notebook | Technique |
|---|---|---|
| | **Module 00 — Counting: What a Number Claims** | |
| `00` | [What a Number in a Humanities Paper Is Claiming](notebooks/00_what_a_number_claims.ipynb) | Reading a quantitative sentence; the three questions every number answers |
| | **Module 01 — Counting: Denominators** | |
| `01` | [Denominators: Why 'How Many' Is Never the Answer](notebooks/01_denominators.ipynb) | Proportions, rates per thousand, and the small-denominator trap |
| | **Module 02 — Counting: Averages** | |
| `02` | [Averages, and What They Hide](notebooks/02_averages.ipynb) | Mean, median, skew, and why 'the average document' may not exist |
| | **Module 03 — Counting: Spread and Shape** | |
| `03` | [Spread and Shape: Why One Number Is Never Enough](notebooks/03_spread_and_shape.ipynb) | Range, quartiles, standard deviation, and distributions that no average describes |
| | **Module 04 — Comparing: Ratios and Logarithms** | |
| `04` | [Ratios and Logarithms: 'How Many Times Bigger'](notebooks/04_ratios_and_logs.ipynb) | Difference vs ratio; logarithms as counted doublings; log scales |
| | **Module 05 — Comparing: Chance and Probability** | |
| `05a` | [Chance and Expectation: What 'Expected' Actually Means](notebooks/05a_chance_and_expectation.ipynb) | Expected counts, observed minus expected, and the G-squared statistic |
| `05b` | [Conditional Probability, and the Question You Actually Asked](notebooks/05b_conditional_probability.ipynb) | Conditional probability, Bayes by re-slicing a table, base rates |
| | **Module 06 — Comparing: Significance** | |
| `06` | [Significance: What a p-Value Says, and What It Does Not](notebooks/06_significance.ipynb) | p-values from resampling; sample-size inflation; multiple comparisons |
| | **Module 07 — Comparing: Effect Size** | |
| `07` | [Effect Size: The Number That Should Have Been Reported](notebooks/07_effect_size.ipynb) | Difference, log ratio, phi and Cramer's V, odds ratio |
| | **Module 08 — Uncertainty: Sampling** | |
| `08` | [Your Corpus Is a Sample, and of What?](notebooks/08_your_corpus_is_a_sample.ipynb) | Population, sampling frame and sample; bias versus noise |
| | **Module 09 — Uncertainty: Resampling and Counting** | |
| `09a` | [Resampling: Bootstrap and Permutation, No Formulae Required](notebooks/09a_resampling.ipynb) | Bootstrap confidence intervals, permutation tests, and list stability |
| `09b` | [Counting Without Listing: How Many Ways Are There?](notebooks/09b_counting_without_listing.ipynb) | Sum and product rules, permutations, combinations, and coincidence |
| | **Module 10 — Uncertainty: Missing Data** | |
| `10` | [Missing Data: Three Kinds of Absence](notebooks/10_missing_data.ipynb) | Deletion, imputation, indicators and sensitivity analysis |
| | **Module 11 — Geometry: Text as Vectors** | |
| `11` | [Text as Vectors: Geometry You Can Draw on Paper](notebooks/11_text_as_vectors.ipynb) | Document-term matrix, term frequency, IDF, and what a dimension is |
| | **Module 12 — Geometry: Distance and Similarity** | |
| `12` | [Distance and Similarity: Cosine, Explained Physically](notebooks/12_distance_and_similarity.ipynb) | Euclidean distance, unit vectors, dot product and cosine similarity |
| | **Module 13 — Geometry: Standardisation and z-Scores** | |
| `13` | [Standardisation and z-Scores: Why Burrows's Delta Works](notebooks/13_z_scores_and_delta.ipynb) | z-scores, common scales, and the three Delta variants |
| | **Module 14 — Geometry: Dimension Reduction** | |
| `14` | [Dimension Reduction: What 'Latent' Means](notebooks/14_dimension_reduction.ipynb) | Projection, explained variance, SVD, and the limits of a 2-D picture |
| | **Module 15 — Models: Prediction and Scoring** | |
| `15` | [Prediction and Its Scoring: Accuracy, Precision, Recall, and the Baseline](notebooks/15_prediction_and_scoring.ipynb) | Baselines, train/test, confusion matrix, precision and recall, leakage |
| | **Module 16 — Models: Regression** | |
| `16` | [Regression: Reading Coefficients as Evidence, Not as a Score](notebooks/16_regression.ipynb) | Least squares, holding constant, odds ratios, collinearity and circularity |
| | **Module 17 — Models: Agreement** | |
| `17` | [Agreement Between Readers: Why Raw Agreement Lies](notebooks/17_agreement.ipynb) | Percent agreement, Cohen's kappa, the prevalence trap, Krippendorff's alpha |
| | **Module 18 — Judgement: Concentration and Restraint** | |
| `18` | [Concentration, Small Samples, and When Not to Test](notebooks/18_concentration_and_when_not_to_test.ipynb) | Lorenz curve, Gini, HHI, expected counts and Fisher's exact test |
| | **Module 19 — Judgement: Networks** | |
| `19` | [Networks: What Centrality Actually Measures](notebooks/19_networks_and_centrality.ipynb) | Nodes, edges, degree, betweenness, closeness and eigenvector centrality |
| | **Module 20 — Judgement: Reading Methods** | |
| `20` | [Reading a Methods Section Critically](notebooks/20_reading_a_methods_section.ipynb) | The twenty-question checklist, and the logic of quantified claims |

## Rebuilding

Notebooks are generated from `colab_pack/` in the coursehub repo.
Edit the content modules there, not the `.ipynb` files:

```bash
python colab_pack/build_pack.py --pack maths --check --zip
```

Every notebook is executed end to end as part of the build, so the worked
answers are known to reproduce the figures quoted in the course.

<!-- END GENERATED -->
