# Finite reconstruction in Lean 4

This project checks the integer form of Section 2 for arbitrary graph size
and every odd arrival label at least three. Its only import outside the
project is `Std.Tactic` from Lean 4.34.0.

## What to check

[MeanSquare.lean](LatticeFiltration/Sieve/MeanSquare.lean) uses namespace
`Sieve.MeanSquare`. The main declaration is
`Sieve.MeanSquare.walker_reconstruction`. If $m=\lfloor N/n\rfloor \lt 2^j$,
the first $j$ measured bits recover $m$. Each step halves the graph cutoff
by integer division. A missing row contributes zero.

| Section 2 statement | Lean declarations |
| --- | --- |
| The list contains exactly the hub and reverse traversals on row $n$, each once. | `mem_origins`, `origins_nodup` |
| The first sieve step keeps precisely the odd cofactors. | `retained_iff`, `report_counts` |
| The joint count for equal reports is a square with the corresponding single count as its root. | `pairs_length`, `report_root` |
| The difference of the roots equals $m\bmod 2$. The matching count equals the differing count plus this bit. | `row_excess`, `bit_eq`, `pair_excess` |
| Halving the cutoff shifts the binary readout by one digit. | `half_row`, `unpack_eq`, `readBits_eq`, `walker_reconstruction` |

For example, the selected origins at arrival 9 with 12 vertices consist of
the hub alone. The graph also has an arrow from 3 to 9, which the origin
filter excludes. Keeping it would change the count.

The module enumerates ordered pairs of eligible steps with replacement.
The paper uses stationarity and independence to convert their counts
into probabilities by dividing by the square of the total degree.
That probabilistic interpretation, the limiting densities, the Fourier
analysis and both mean-square estimates remain written arguments.

## Reproduce the local check

Run these commands in this directory with the pinned Lean toolchain.
There are no third-party package dependencies.

```sh
lean --version
sha256sum LatticeFiltration/Sieve/MeanSquare.lean
lake build
lake env leanchecker -v LatticeFiltration.Sieve.MeanSquare
lake env lean Audit.lean
```

[Audit.lean](Audit.lean) reports the axioms used by every public theorem.
The following local run on 21 December 2026 completed successfully.
The source digest identifies the checked module. A journal verification
tier depends on the journal's own replay.

```text
Lean (version 4.34.0, x86_64-unknown-linux-gnu, commit 293d5d0c0c3f3dded4688b3ccd6a33939ac5102b, Release)
11a71b20041122bd2f7e6eb7cac979fb8b34f9d2b57cce5a1882ce6eb2c6a573  LatticeFiltration/Sieve/MeanSquare.lean
✔ [2/4] Built LatticeFiltration.Sieve.MeanSquare (1.2s)
✔ [3/4] Built LatticeFiltration (275ms)
Build completed successfully (4 jobs).
replaying LatticeFiltration.Sieve.MeanSquare
'Sieve.MeanSquare.row_excess' depends on axioms: [propext, Quot.sound]
'Sieve.MeanSquare.half_row' depends on axioms: [propext]
'Sieve.MeanSquare.unpack_eq' depends on axioms: [propext, Quot.sound]
'Sieve.MeanSquare.mem_origins' depends on axioms: [propext, Quot.sound]
'Sieve.MeanSquare.origins_nodup' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.retained_iff' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.report_counts' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.pairs_length' depends on axioms: [propext]
'Sieve.MeanSquare.report_root' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.bit_eq' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.pair_excess' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.readBits_eq' depends on axioms: [propext, Classical.choice, Quot.sound]
'Sieve.MeanSquare.walker_reconstruction' depends on axioms: [propext, Classical.choice, Quot.sound]
```
