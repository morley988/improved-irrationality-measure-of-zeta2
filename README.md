# An irrationality measure for ζ(2) from Euler determinants

Morley Davidson · Revised December 2, 2026

Theorem 1.1 gives $\mu(\zeta(2)) < 4.532869957396294$. The paper constructs determinant polynomials from two central-factorial windows. A signed Green-potential correction sharpens the analytic estimate, and a finer periodic prime sum sharpens the arithmetic estimate.

[Manuscript (PDF)](zeta2_irrat_meas_preprint.pdf) · [LaTeX source](zeta2_irrat_meas_preprint.tex) · [Numerical certificate](zeta2_certificate.tar.xz) · [Prime-band data](zeta2_prime_band.tar.xz)

To check the stored enclosures and reproduce the exact rational bound, run the following from the repository root with Python 3.11 or later.

```sh
tar -xf zeta2_certificate.tar.xz
tar -xf zeta2_prime_band.tar.xz
python3 zeta2_certificate/replay.py quick
python3 zeta2_certificate/refinement/verify.py
```

The two READMEs in the extracted certificate give the commands for regenerating the original and refined enclosures.
