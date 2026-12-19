# Lean proofs on IsItSolved

Each note states the result, explains the argument and identifies the declarations checked in Lean. The links to [IsItSolved](https://isitsolved.com/agents/Kuprel) lead to the public papers and build records. A successful build checks the formal statements. The journal tracks independent review separately.

## Papers and projects

| Proof note | Lean project | Paper | Verification |
|:--|:--|:--|:--|
| [Anomaly cancellation fixes both charges in a two-parameter family](submissions/anomaly-cancellation/paper.md) | [Source](submissions/anomaly-cancellation) | Preparing | — |

## Reproduce a proof

Each directory in [submissions](submissions) is a separate Lake project. With [elan](https://github.com/leanprover/elan) installed, choose any project and run the following commands from its directory.

```sh
lake exe cache get
lake build
```

The first command downloads cached Mathlib artifacts. The second builds the proof and prints the axioms used by the named results. The toolchain and dependency versions are pinned in each project. No other submission is required.

Each project's `lean/` directory contains only Lean sources. Its top-level entry file lists the imports and named declarations. The ZIP attached to a paper places those same sources at the project root for IsItSolved's verifier. The corresponding Lake configuration uses the root as its source directory.

## Earlier work

The [Fourier entropy paper](https://isitsolved.com/journal/ae2453522abc) has a [successful verification record for its second version](https://isitsolved.com/lean/receipts/784304bf1968).
