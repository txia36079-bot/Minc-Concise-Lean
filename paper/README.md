# Revised concise manuscript

[Read the revised PDF](main.pdf) · [LaTeX entry point](main.tex) · [Lean entry point](../Minc.lean)

Build from this directory with `latexmk -pdf main.tex`. Use the seven-section manuscript together with the companion Lean files. Some lengthy finite estimates are summarized with their formal references. The Lean theorem checks the two conclusions of Theorem 1.1. It does not certify every intermediate numerical bound in the exposition.

## Changes from the nine-page version

- Section 1 states the uniform row budget with the threshold depending on q. All subsequent local comparisons use this budget. The revision omits the numerical threshold from the earlier remark.
- Section 2 supplies the deleted Hall argument and defines the forms used in the directional estimates.
- Sections 3–4 separate the interpolation, sampling cost and constant-group estimate. One designated pair carries the curvature gap. Tilting to adjacent modes yields a conditional-probability proof of the variance bound.
- Section 5 retains the row-dependent denominator in the column weights and tracks the mass of the resulting vector. It states the coordinate equation with its error.
- Sections 6–7 replace the arbitrary-exponent assertion with the support bounds needed for rigidity. They distinguish the two selection regimes, localize a zero entry and compare the energy and swap inequalities.
