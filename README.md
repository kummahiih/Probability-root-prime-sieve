# Moving sieve boundaries and the mean square of the Riemann zeta function

**Second draft · 21 December 2026** · Pauli Rikula · Independent researcher

[Read the paper](sieve-mean-square.pdf) · [Worked chapter](chapter.md) · [Literature study](literature.md) · [LaTeX](sieve-mean-square.tex) · [BibTeX](references.bib) · [Claim map](CLAIM_MAP.md) · [Submission files](certxiv-submission.zip)

## What changes when the graph grows?

Two walkers arrive at 3. At size 12 their eligible origins are 1, 6, 9 and 12. The sieve keeps two and deletes two. At size 15 another retained origin appears. The balance changes from zero to one. At size 18 it returns to zero.

Each arrival has its own schedule. When the graph doubles, arrival 3 gains about a third of the original graph size in new origins, arrival 5 gains a fifth, and so on. Adding these fractions gives a harmonic sum. That is the source of the logarithm in both calculations.

## What the paper proves

1. **A finite graph captures a predictable share of the leading term.** The binary signal and the fractional signal reconstructed from it have the same leading weighted energy, T log min(X,T). Here X is the starting graph size and T is the frequency cutoff. If X grows like the square root of T, the limiting share of T log T is one half. The product of the two signals’ jumps alternates in sign, so their mixed integral loses the logarithm.
2. **The continuous calculation recovers a classical mean square.** Preserving squared length when changing to logarithmic size supplies the exponent one half. Fourier analysis of the fractional signal then gives the Riemann zeta function on the critical line divided by its argument, with a minus sign. Counting the crossings and controlling their overlaps gives the classical two-term mean square with Ingham’s error bound.

These are results about averages. They do not determine the locations of individual zeros. The paper claims no improvement to the classical zeta bound.

## How to read version 2

| Pages | What to look for |
|---|---|
| 1–2 | Where the probability roots come from and how they give binary digits |
| 3–5 | Two rows followed through a doubling, the meaning of each factor in the energy and the count from 10 to 15 |
| 6–7 | Proof of the finite estimate and the change of variables that gives the critical line |
| 8–11 | Disjoint crossings, overlapping crossings and the return to a sharp frequency interval |
| 12–13 | What graph size suffices, verification scope, authorship and linked references |

The [first draft](https://github.com/kummahiih/python-lattice-filtration-equations/blob/c61d90d3c3b60db499ae761cc02ddc3a94c544a4/paper/sieve-mean-square/sieve-mean-square.pdf) and [original chapter](https://github.com/kummahiih/python-lattice-filtration-equations/blob/c61d90d3c3b60db499ae761cc02ddc3a94c544a4/doc/sieve-mean-square.md) remain available. This revision expands the explanation and the finite checks. The two theorem statements and their scope are unchanged.

## Reproduce the finite calculations

Run from the root with a standard Python 3.10 or later installation.

```bash
python -I -S -B verify_sieve_mean_square.py
python -B -m doctest chapter.md verify_sieve_mean_square.py
sha256sum -c SHA256SUMS
```

The [verifier](verify_sieve_mean_square.py) constructs the divisibility graph directly and checks the probability roots on 992 rows. It replays the worked example at arrivals 3 and 5, compares 145 finite windows and encloses the disjoint part of six crossing integrals using rational arithmetic. Compare the output with [expected-output.txt](expected-output.txt). The [code snapshot](https://github.com/kummahiih/Probability-root-prime-sieve/tree/19b1a7071dc4aa542197787511c8ec9dc003402d) is cited in the paper.

The [verification ZIP](sieve-mean-square-verification.zip) also contains the [Lean arithmetic module](https://github.com/kummahiih/python-lattice-filtration-equations/blob/c61d90d3c3b60db499ae761cc02ddc3a94c544a4/lean/LatticeFiltration/Sieve/MeanSquare.lean) with its toolchain version. It covers row lengths and binary digits. The Fourier analysis and the two asymptotic theorems are written proofs. See the [claim map](CLAIM_MAP.md) for precise limits.

## certXiv submission materials

The [submission ZIP](certxiv-submission.zip) contains the matching PDF, LaTeX source, [abstract](abstract.txt), [BibTeX](references.bib) and [form details](SUBMISSION.md). The [replay manifest](certxiv.json) runs the standard-library verifier at the root of this public repository. Version 2 means the second manuscript draft. No journal identifier has been assigned here.

The original research project tracks the revised text in [PR #304](https://github.com/kummahiih/python-lattice-filtration-equations/pull/304). To rebuild the PDF, run `pdflatex -halt-on-error sieve-mean-square.tex` three times with a full TeX Live installation. The bibliography and both diagrams are in the source.
