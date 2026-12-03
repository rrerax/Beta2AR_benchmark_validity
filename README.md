# β2-AR benchmark validity: the December 2026 analyses

A companion repository to
[`rrerax/Beta2AR_SupervisedEnOpt_Screening`](https://github.com/rrerax/Beta2AR_SupervisedEnOpt_Screening).

It carries the analyses that changed that project's conclusion, isolated here so
the main repository can stay at its October state until the merge decision is
made. The directory layout mirrors where these files would live inside the main
repository, so merging is a copy of `followup_2026-12-01/` and `docs/`, not a
rewrite.

**Nothing here runs docking, and nothing here needs docking results that are not
already stored.** Every script reads a score table or a ChEMBL record; the whole
repository is reproducible in one session on a laptop.

## The result in one paragraph

On the β2-AR validation pool of 206 literature actives against 2,978 DUD-E
decoys, Crippen logP alone — no docking score, no model — reaches AUROC **0.738**
and top-1% enrichment **1.94**. The correctly oriented five-conformation docking
mean reaches **0.719** and **1.94**. A three-descriptor XGBoost reaches
**0.785–0.800**. The pool is therefore separable by lipophilicity, and no AUROC
or enrichment measured on it is attributable to the docking protocol: the paper's
headline claim that supervised reranking "roughly doubles top-1% enrichment
against the mean" was arithmetically right and attributively empty, because the
baseline it doubled is exactly what logP alone gives. Restricting to a
caliper-matched window where logP medians agree collapses every signal to
0.60–0.63 and drives logP itself to chance. In the one pool large enough to carry
the pre-registered pass rule, the learned ranker loses to a single active-state
structure on **0 of 10 seeds** (0.582 against 0.584), and the five-conformation
mean is worse than that single structure (0.553; bootstrap 0.499–0.608).

**One conformation is enough, and the benchmark was measuring lipophilicity.**

![Benchmark validity](figures/fig9_benchmark_validity.png)

## What is in here

| Path | Contents |
|---|---|
| `followup_2026-12-01/exam_evaluable_2026-12-01/` | the evaluable exam, the pool-capacity measurement, single-signal and single-property baselines, the reproduction of the published numbers, and Figure 9 |
| `followup_2026-12-01/fep_anchors_2026-12-01/` | a ChEMBL query for β2-AR congeneric Ki series, and the assay-state ambiguity that limits them |
| `docs/calibration_2026-12-01.md` | every earlier claim in this line of work, marked held / corrected / refuted after these runs |
| `docs/fep_handoff.md` | what has to be true before a relative free-energy calculation is worth starting, with the measured compute cost |
| `figures/` | Figure 9, 400 dpi and vector, drawn by script rather than transcribed |

Each subfolder has its own README with the numbers and the limits of what they
support.

## Run it

The screening repository must be checked out somewhere, because the analyses read
its score tables. Resolution order is: the `BETA2AR_REPO` environment variable,
then this file's ancestors, then a sibling directory named
`Beta2AR_SupervisedEnOpt_Screening` or `Beta2AR_EnOpt_GPCR_Screening`.

```bash
pip install -r requirements.txt

# set this only if the sibling lookup fails
# export BETA2AR_REPO=/path/to/Beta2AR_SupervisedEnOpt_Screening

python followup_2026-12-01/exam_evaluable_2026-12-01/single_property_full_pool.py
python followup_2026-12-01/exam_evaluable_2026-12-01/pool_capacity.py
python followup_2026-12-01/exam_evaluable_2026-12-01/single_signal_baselines.py
python followup_2026-12-01/exam_evaluable_2026-12-01/reconcile_with_september.py
python followup_2026-12-01/exam_evaluable_2026-12-01/run_exam_v2.py
python followup_2026-12-01/exam_evaluable_2026-12-01/figure9.py

# needs network access to www.ebi.ac.uk
python followup_2026-12-01/fep_anchors_2026-12-01/find_adrb2_anchors.py
```

Rough timings on an i7-9750H: a few seconds each for the first five, about 90 s
for `run_exam_v2.py` (thirty out-of-fold fits), about 5 minutes for the ChEMBL
query.

## What is deliberately not here

- **No docking scores and no structures.** Those stay in the main repository; this one reads them in place. Copying the 24 MB score table would create two sources of truth.
- **No manuscript text.** The paper revision lives in [`rrerax/supervised-enopt-preprint`](https://github.com/rrerax/supervised-enopt-preprint), where the sections, tables and figures are assembled. This repository holds the analyses that revision is built on.
- **No claim about activity.** Every pool here uses unlabelled library molecules or generated decoys as negatives. Not one is a measured non-binder, so all of these numbers are ranking statements.

## Two measurements added on 3 December

`pool_size_scaling.py` re-matches with a higher negatives-per-active cap. The December exam used a cap of five, giving 1,196 molecules and 11 top-1% slots. Raising the cap costs no docking, because the negatives were already docked:

| Cap | Actives | Negatives | Molecules | top-1% slots | 4LDE AUROC | logP | EF1% |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 | 203 | 993 | 1,196 | 11 | 0.584 | 0.507 | 0.49 |
| 20 | 200 | 3,529 | 3,729 | 37 | 0.596 | 0.514 | 1.00 |
| **50** | **198** | **6,365** | **6,563** | **65** | **0.609** | **0.513** | **1.01** |

The December figure of 0.584 was therefore an underestimate caused by the pool size. logP stays at chance at every cap, which is the check that the calipers work. EF1% stays at about 1: the docking signal exists in the overall ranking but not at the head of the list, which is the only part a screen uses.

`capacity_scaling.py` asks whether the ceiling is model capacity or information. It is information:

| Model | AUROC |
|---|---:|
| logistic regression, 6 parameters | 0.5692 |
| XGBoost depth 3 | **0.5835** |
| XGBoost depth 6 (used in the paper) | 0.5754 |
| XGBoost depth 12 | 0.5665 |
| XGBoost depth 12, 200 trees | 0.5565 |

Adding capacity makes it worse. The five docking scores correlate at 0.74-0.96 pairwise, which is about 1.2 independent features. That is why residual connections and attention do not address this problem: they are fixes for optimisation difficulty and long-range dependence, not for an input with one feature's worth of information.

`recompute_stage2_baselines.py` corrects a sign error in the published Stage-2 baselines, described in `docs/calibration_2026-12-01.md` in the main repository.

## The forward plan

`docs/plan_fix_benchmark_then_features_2026-12-03.md` sets out two stages: fix the benchmark (zero docking cost, the cap table above), then replace the five docking scores with 44 contact features (15,920 docking runs, requires poses that are no longer on disk). It also lists six approaches already measured and rejected, so they are not retried.

## The two limits that matter

1. **The evaluable pool is small.** Eleven top-1% slots is the minimum that satisifies the pre-registered rule, and at eleven slots the enrichment factor is noisy: the ensemble places about four actives in its top eleven while 4LDE places about one, at equal AUROC. AUROC, EF5% and EF10% are the usable columns; EF1% is not.
2. **The pool that is large enough drops the same-scaffold constraint**, which makes it a coarser control than the pre-registered primary pool. That primary pool cannot be evaluable at any negatives-per-active cap: only 51 of 206 actives have a same-scaffold caliper match, and 667 such negatives exist in total, so it tops out at 718 molecules and 7 slots.

Full accounting of what was confirmed, corrected and refuted is in
[`docs/calibration_2026-12-01.md`](docs/calibration_2026-12-01.md).

## Provenance

Derived from `rrerax/Beta2AR_SupervisedEnOpt_Screening`, whose October 2026
decision record (`followup_2026-10-16/exam_2026-10-22/exam_decision.json`) is left
intact on purpose: the December exam is a new file
(`exam_decision_v2.json`), not an overwrite. The reason the October exam could not
be scored is preserved as part of the record.

Data: ChEMBL 37 via the public API; PDB entries 2RH1, 5D5A, 3SN6, 4LDE, 4LDL.
Software: RDKit, scikit-learn, XGBoost, pandas, NumPy, Matplotlib.
