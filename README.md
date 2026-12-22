# Knockoffs and Controlled Variable Selection, Part II

**Feature statistics, coin flips, and the proof of FDR control**

Lecture for *Advanced Topics in Statistical Learning* (52021), Hebrew University of Jerusalem
Gavriel Nelson · 21 December 2026 · second hour of the session (the first hour, on nulls, the FDR and knockoffs, was given by Yuval Jarach)

Main source: E. Candès, Y. Fan, L. Janson and J. Lv, *Panning for gold: 'model-X' knockoffs for high dimensional controlled variable selection*, JRSS-B 2018, [arXiv:1610.02351](https://arxiv.org/abs/1610.02351), Sections 3.2 and 3.3.

## What's here

| File | Contents |
|---|---|
| [`notes/Knockoffs_Lecture.pdf`](notes/Knockoffs_Lecture.pdf) | Lecture notes (13 pp.): the lecture plan, definitions, a complete proof of the FDR theorem, worked examples |
| [`notes/Knockoffs_Lecture.tex`](notes/Knockoffs_Lecture.tex) | LaTeX source of the notes; figures in [`notes/figs/`](notes/figs) |
| [`Knockoffs_live_demos.ipynb`](Knockoffs_live_demos.ipynb) | Demo notebook with the three simulations from the lecture, in the same order as the notes |

## The idea in one paragraph

We want to select the variables that matter for *Y* while keeping the expected share of false selections (the FDR) below a level *q*. Give every variable Xⱼ a fake copy, its knockoff, and compute a statistic Wⱼ that is positive when the original looks more important than the copy. For a variable that does not matter, original and copy are interchangeable, so the sign of Wⱼ is a fair coin flip. The negative Wⱼ therefore estimate how many of the positive ones are false. Knockoffs+ picks the lowest threshold *t* at which (1 + #{Wⱼ ≤ −t}) / #{Wⱼ ≥ t} ≤ q, and this controls the FDR at level *q* in finite samples, whatever the relationship between *Y* and *X*. The price is that the distribution of *X* must be known.

## Lecture plan (60 minutes)

| # | Part | Min | Content |
|---|---|---:|---|
| 1 | Where we are | 3 | Review and introduction |
| 2 | Feature statistics | 8 | Scores (Z, Z̃) and the contrast Wⱼ; the lasso with p = 2; flip-sign property |
| 3 | The coin-flip lemma | 7 | Statement and proof |
| 4 | Estimating the FDP | 4 | The negatives count the false positives |
| 5 | Thresholds and the FDR theorem | 8 | τ and τ₊; worked example with p = 10; why knockoffs+ uses +1 |
| 6 | Probability review | 6 | σ-algebras, conditional expectation, supermartingales, optional stopping with proof |
| 7 | Proof of the FDR theorem | 15 | Algebra, conditioning, a supermartingale, a binomial sum |
| 8 | Sensitivity to the model for X | 3 | Where the law of X entered |
| 9 | Wrap-up | 6 | Take-aways; questions |

## The simulations

| # | Notes section | What it shows |
|---|---|---|
| 1 | §3 The coin-flip lemma | Null statistics are positive about half the time; non-nulls almost always |
| 2 | §4 Estimating the FDP | One data set: the lasso alone selects 38 variables, 10 of them null; the knockoff estimate against the true FDP |
| 3 | §7 Proof of the FDR theorem | A stopping time against a rule that peeks ahead, averaged exactly over all 2¹⁶ sign patterns |

Simulation 1 uses 200 data sets in the notebook, to keep it fast, and 2000 in the notes, so its figures differ slightly. Raise `REPS` to get closer.

## Running the notebook

```bash
pip install -r requirements.txt
jupyter notebook Knockoffs_live_demos.ipynb
```

It needs no data files and runs in seconds on a laptop. To run it on **Google Colab**, open the notebook from GitHub (File → Open notebook → GitHub tab).

## Rebuilding the notes

```bash
cd notes && latexmk -pdf Knockoffs_Lecture.tex
```

## References

- E. Candès, Y. Fan, L. Janson and J. Lv, Panning for gold: 'model-X' knockoffs for high dimensional controlled variable selection, *J. R. Stat. Soc. B* 80 (2018) 551–577, arXiv:1610.02351
- R. F. Barber and E. Candès, Controlling the false discovery rate via knockoffs, *Ann. Statist.* 43 (2015) 2055–2085
- R. F. Barber, E. Candès and R. Samworth, Robust inference with knockoffs, *Ann. Statist.* 48 (2020) 1409–1431

The notes were drafted with LLM assistance (Claude), as the course allows.
