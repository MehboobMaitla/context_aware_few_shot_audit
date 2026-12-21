# Context Flips

**When the same gene means different things in different tissues, how much does a pooled model lose, and how few labeled cells does it take to adapt?**

A small simulation study inspired by the MEDLI Lab's focus on *contextual error*: predictions that look reasonable but ignore critical context. It is an independent exploration, not a reproduction of any published method.

## Motivation

Biomedical models are often trained on pooled data from many tissues, cell types or patient groups. If a biomarker's direction of effect depends on context, a pooled model can average the contexts away. It can also stay confident while being wrong in a context it has not seen. This project measures that failure in a controlled setting and tests a lightweight fix that uses a few labeled examples from the new context.

## Method

Everything is simulated, so the true context-dependence is known.

- 8 contexts (think tissues) with 400 cells each and 60 genes. Each context has its own baseline expression shift.
- A disease label changes gene expression. Most genes carry a shared effect, but a subset of *context-dependent* genes **flips sign** between two groups of contexts.
- Evaluation is **leave-one-context-out**: train on 7 contexts, then predict the 8th using `k` labeled support cells per class.
- Each test context is centered on its own mean expression, which needs no labels.

| Model | Description |
|---|---|
| `pooled` | one logistic regression on all training contexts |
| `pooled + support` | pooled, retrained with the support cells upweighted |
| `support only` | logistic regression on the support cells alone |
| `context-aware mixture` | one model per training context, mixed with weights set by how well each model explains the support cells |

The notebook also includes a **context audit**: it flags genes whose coefficient sign disagrees across per-context models.

## Results

Accuracy (%) on the held-out context, averaged over 6 simulations × 8 held-out contexts, with 30 of 60 genes context-dependent.

| Model | k=0 | k=1 | k=2 | k=4 | k=8 | k=16 |
|---|---|---|---|---|---|---|
| pooled | 87.6 | 87.6 | 87.6 | 87.7 | 87.7 | 87.6 |
| pooled + support | 87.6 | 87.9 | 87.8 | 88.0 | 88.4 | 88.8 |
| support only | 50.0 | 85.5 | 92.7 | 96.9 | 98.6 | 99.2 |
| context-aware mixture | 26.0 | 98.6 | 99.7 | 99.7 | 99.7 | 99.7 |

Accuracy at k=4 versus the number of context-dependent genes:

| Context-dependent genes | 0 | 10 | 20 | 30 | 40 |
|---|---|---|---|---|---|
| pooled | 95.1 | 93.3 | 92.7 | 87.2 | 81.1 |
| context-aware mixture | 95.1 | 98.1 | 99.5 | 99.7 | 99.8 |

## Findings

1. **Pooled accuracy falls as context-dependence grows**, from 95.1% to 81.1%, and extra support cells barely help it.
2. **About 2.4% of pooled predictions are confident (≥0.9) and wrong.** The mixture has none in this setup.
3. **One labeled cell per class is enough to identify the right context**, lifting the mixture from 26.0% to 98.6%.
4. **With zero labels, the mixture is below chance (26.0%).** It averages source contexts, and here more sources sit in the opposite group, so the average points the wrong way. Without a context cue, the data cannot tell which contexts apply.
5. **The audit finds the context-dependent genes** with 100% recall and 86.3% precision.

## Impact

For rare-disease and cross-tissue settings where labeled data is scarce, these results suggest two inexpensive practices: audit coefficients for sign disagreement across contexts before pooling, and adapt to a new context with a small support set rather than assuming pooled behavior transfers. This is a conceptual demonstration of the failure mode and a baseline for it, not a clinical method.

## Limitations

- **All data is synthetic.** It uses Gaussian, linear effects and exactly two context groups. Real expression is count-based and the contexts are far more varied.
- The mixture can only reweight the contexts it was trained on, so it cannot handle a context unlike any source.
- The zero-shot result depends on how many sources fall in each group.
- Hyperparameters (regularization, upweighting factor) were fixed by hand.
- The audit uses per-context models trained on labeled data from every context.

## Next steps

Replace the simulation with public single-cell data, where cell types or tissues are the contexts and the label is a disease or perturbation state. Then compare against context-conditioned neural models and add calibration metrics.

## Run it

Open `context_aware_few_shot_audit.ipynb` in Google Colab and choose **Runtime → Run all**. It needs only NumPy, pandas, scikit-learn and Matplotlib, and takes under a minute.

## Author

Mehboob Ahmad · [GitHub](https://github.com/MehboobMaitla) · [LinkedIn](https://www.linkedin.com/in/mehboobmaitla/)
