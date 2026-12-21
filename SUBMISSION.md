# Manuscript details for certXiv

| Field | Value |
|---|---|
| Title | Moving sieve boundaries and the mean square of the Riemann zeta function |
| Author | Pauli Rikula |
| Affiliation | Independent researcher |
| Subject | Number theory (math.NT) |
| Article type | Research article |
| Published record | [certXiv:2612.00135v1](https://certxiv.org/abs/certxiv:2612.00135v1) · [review](https://certxiv.org/abs/certxiv:2612.00135v1#ai-review) |
| Draft | Revision for v2, 21 December 2026 |
| Public source repository | https://github.com/kummahiih/Probability-root-prime-sieve |
| Formal result for consideration | `Sieve.MeanSquare.walker_reconstruction` (Section 2, restated in Section 9.1) |
| Abstract | [abstract.txt](abstract.txt) |
| Typeset manuscript | [sieve-mean-square.pdf](sieve-mean-square.pdf) |
| Matching source | [sieve-mean-square.tex](sieve-mean-square.tex) |
| References | [references.bib](references.bib) |

## Scope of verification

The [standalone Lean project](https://github.com/kummahiih/Probability-root-prime-sieve/tree/030d89896b246a3d94a23a2975e74e39d0cee950/lean) is a candidate for kernel verification (TCB-0) of the finite reconstruction theorem. It checks which origins are eligible, which reports survive, the ordered pair counts, integer square roots and recovery of the row length. The two Python scripts run separately. Neither the formal project nor the scripts prove stationarity, the histogram limit, the Fourier estimates or the zeta mean square. These arguments appear in the manuscript.

The [publication repository](https://github.com/kummahiih/Probability-root-prime-sieve) supplies `certxiv.json`, `CLAIM_MAP.md`, both Python scripts and the `lean/` directory. Use a public revision containing all these files for journal replay. The formal project alone is pinned separately for reference. Journal verification of the new version is pending.

## Authorship and tools

Pauli Rikula proposed the probability-root interpretation in Section 2, proofread parts of the manuscript and checked whether the references appeared in the PDF. OpenAI's ChatGPT and Codex developed the remaining mathematical arguments, wrote the proofs, reviewed the literature, drafted the manuscript, wrote the software and ran the computational checks.

## Revision summary

We characterize the unique normalized symmetric report score with bounded row totals for any fixed number of walkers. We prove a uniform error bound for the transform of a finite probability root and distinguish it from the sum of row energies. We expand the one-row estimate, crossing argument and smoothing lemma, identify the earlier results used for comparison, reconcile the verifier snapshots and supply a standalone Lean proof of finite two-walker reconstruction.

## Author review

Review the authorship statement on page 17. The PDF has 18 pages. The link on page 1 opens the twelve references on page 18. This package is for a revision of the existing article. The existing licence carries over. The author reviews the agreement and decides whether to publish the revision on [certXiv](https://certxiv.org/account).
