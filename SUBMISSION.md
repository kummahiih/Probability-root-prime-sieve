# Manuscript details for certXiv

| Field | Value |
|---|---|
| Title | Moving sieve boundaries and the mean square of the Riemann zeta function |
| Author | Pauli Rikula |
| Affiliation | Independent researcher |
| Subject | Number theory (math.NT) |
| Article type | Research article |
| Published record | [certXiv:2612.00135v2](https://certxiv.org/abs/certxiv:2612.00135v2) · [review](https://certxiv.org/abs/certxiv:2612.00135v2#ai-review) |
| Draft | Revision for v3, 21 December 2026 |
| Public source repository | https://github.com/kummahiih/Probability-root-prime-sieve |
| Formal result for consideration | `Sieve.MeanSquare.walker_reconstruction` (Section 2, restated in Section 9.2) |
| Abstract | [abstract.txt](abstract.txt) |
| Typeset manuscript | [sieve-mean-square.pdf](sieve-mean-square.pdf) |
| Matching source | [sieve-mean-square.tex](sieve-mean-square.tex) |
| References | [references.bib](references.bib) |

## Scope of verification

The [Lean project replayed for v2](https://github.com/kummahiih/Probability-root-prime-sieve/tree/99c90872e7ed1a7cfbd4f5f7066cb452d7b872a5/lean) proves finite reconstruction from the reports of two walkers. The [journal report](https://certxiv.org/objects/verifications/job-02e2a0f6b1ba/FYKODVEZEEMGTO2RGHS4YF2MG2/report.json) records 16 inspected names and 15 verified declarations, including `readBits_eq` and `unpack_eq`. The final theorem composes these steps. The [author's combined claim](https://certxiv.org/abs/certxiv:2612.00135v2#claim-walker-reconstruction) has paper-level evidence.

For a new replay, use the public v3 commit of the [publication repository](https://github.com/kummahiih/Probability-root-prime-sieve) with `certxiv.json`, three independent script invocations and the unchanged `lean/` tree. The claim map and source guide identify the scope and provenance of each check. Stationarity, the general score theorem, the histogram limit and the energy estimates have written proofs. Version 3 has no journal verification record in this package.

## Authorship and tools

Pauli Rikula proposed the probability-root interpretation in Section 2, proofread parts of the manuscript and checked whether the references appeared in the PDF. OpenAI's ChatGPT and Codex developed the remaining mathematical arguments, wrote the proofs, reviewed the literature, drafted the manuscript, wrote the software and ran the computational checks.

## Revision summary

Version 3 corrects our substitution into Proposition 98 of Báez-Duarte, Balazard, Landreau and Saias. For a positive increment the quadratic coefficient is $-3/4$. Sections 9 and 9.1 show both derivations, give the conversion to the weighted distance and report an independent full-integral test at three scales. Sections 6–8 and the two energy theorems are unchanged. The new text distinguishes the historical results, links to the exact earlier chapter and verifier snapshots and explains the scope of the v2 replay.

## Author review

The authorship statement is on page 18 of 19. The link on page 1 opens the twelve references on page 19. This package is for a revision of the existing article. The author reviews the licence and agreements and decides whether to publish the revision on [certXiv](https://certxiv.org/account).
