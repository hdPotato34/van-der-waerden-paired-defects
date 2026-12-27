# Paired addition defects and van der Waerden numbers

**Preprint · 27 December 2026** · [Read the paper (PDF, 46 pages)](paired-defects.pdf) · [LaTeX source](paired-defects.tex)

**Lean verification is pending.** The formal proofs in the [earlier paper by Dominic H](https://github.com/hdPotato34/van-der-waerden/tree/v1.0.0) cover the results cited from that work. The new arguments are presented here for review.

## Main result

Let $W(r,k)$ be the least interval length that forces a monochromatic arithmetic progression of length $k$ in every $r$-colouring. For $r \ge 2$ and $k \ge 3$, Theorem 1.1 gives

$$
\log\log W(r,k) \ll k^3\log(2k)\log r.
$$

For two colours with target lengths $3 \le k \le \ell$, the corresponding bound is

$$
\log\log W_2(k,\ell) \ll k^3\log(2k)\log(2\ell/k).
$$

Theorem 1.1 also gives a density bound for sets of density at least $1/r$ and a sharper estimate for sets of high density. All logarithms are natural.

## Proof map

| Sections | Task | Source |
|---|---|---|
| 1–2 | Use nested partitions and normalized densities to get an increment whose cost is proportional to the logarithmic gain. | [Statements](overview.tex), [counts](counting.tex) |
| 3 | Use a prediction on a punctured cube and remove one shift at a time on fresh intervals. The one remaining analytic input is Proposition 3.1. | [Descent](descent.tex) |
| 4–5 | Flatten a list of multilinear polynomials in one restriction. Use two integer coefficients on three inputs per axis to recover a prescribed average. | [Polynomials](flatten.tex), [projections](projection.tex) |
| 6–7 | Compress the entire list on a grid by sampling along common directions. Combine blocks of axes in balanced order. | [Sampling](grids.tex), [compression](compression.tex) |
| 8–9 | Orient each line with four random pivots. Make the models on subarrays independent of omitted arguments. Separate the sampled positions and prove commutation in the appropriate quotient. | [Orientation](orientation.tex), [canonical spaces](canonical.tex) |
| 10–11 | Lift the bases simultaneously, correct the cocycles, and use either factor of each error term to interpolate. The number of treated arguments doubles at each stage. | [Defects](defects.tex), [restriction](restriction.tex) |
| 12 | Detect the maximal prime powers in the last denominator using a new common grid. Assemble the estimates for Proposition 3.1. | [Moving spectra](box.tex) |
| 13 | Derive polynomial determination by genuine binary traces, a discrepancy bound and a sufficient condition for a full-length rank-zero certificate. | [Words and strips](words.tex) |

## Building the paper

From the repository root, run the following command with [Tectonic](https://tectonic-typesetting.github.io/) installed.

```sh
mkdir build
tectonic --outdir build paired-defects.tex
```

The compiled paper is written to `build/paired-defects.pdf`. The bibliography is in [references.tex](references.tex).
