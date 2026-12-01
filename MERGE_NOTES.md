# How this repository relates to the other two

Three repositories now hold parts of the same line of work. This note says which
holds what, so a later merge decision does not have to rediscover it.

## The three

| Repository | Holds | State |
|---|---|---|
| `Beta2AR_SupervisedEnOpt_Screening` | the docking screen itself: 149,325 runs, the 29,865 × 5 score matrix, DUD-E decoys, the October decision records, the pose-gate work | unchanged from October except for the December revision notes added to `README.md`, `PROJECT_INDEX.md` and `docs/method_notes.md` |
| `supervised-enopt-preprint` | the manuscript: section drafts, tables, figure legends, the assembled full text | revised to v2 on 1 December; the December edits are uncommitted there |
| **this repository** | the December analyses that both of the above now depend on | new |

## Why the split

The December work answers a question about benchmark validity, and it needed to
be runnable without touching the screening repository's October state. Keeping it
separate means the October conclusion and its decision record stay exactly as
published, including the reason the October exam could not be scored, which is
itself part of the record.

The layout here mirrors the main repository, so merging is a copy:

```text
followup_2026-12-01/     -> Beta2AR_SupervisedEnOpt_Screening/followup_2026-12-01/
docs/calibration_2026-12-01.md -> Beta2AR_SupervisedEnOpt_Screening/docs/
docs/fep_handoff.md            -> Beta2AR_SupervisedEnOpt_Screening/docs/
figures/fig9_benchmark_validity.* -> supervised-enopt-preprint/figures/
```

The scripts already work in either location, because they look up the screening
repository rather than assuming a path.

## What would have to change on a merge

Nothing in the code. On a merge:

1. Move the two folders under the main repository. The scripts will find the
   score tables through their own ancestors and stop using the sibling lookup.
2. Delete this repository's duplicate copies of `docs/` and `figures/`, or keep
   them and let the main repository's versions be canonical. Keeping both is the
   failure mode to avoid: the calibration note is the one document that must not
   fork.
3. Update the main repository's `followup_2026-12-01/README.md` links if the
   relative depth changes. It currently links `docs/` at the repository root.

## What should not be merged

The `fep_anchors_2026-12-01/` folder is a data shortlist, not a result about this
receptor. It is included because it establishes that the free-energy route is
blocked by pose rather than by the absence of measured series, which is a
statement the manuscript makes in §4.6. If the manuscript drops that section, the
folder can be dropped with it.
