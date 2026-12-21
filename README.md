# Scale Factor Area and Volume Problem Solver

A problem-solving study tool for length, area and volume scale factors in similar shapes, with worked steps, checks and practice questions.

## Live page

Open the solver: https://samirhail917-collab.github.io/scale-factor-area-volume-problem-solver/

## What it does

- Starts from the length scale factor k, an area ratio, or a volume ratio.
- Shows the area factor k-squared and volume factor k-cubed with worked steps.
- Scales a given original area and volume.
- Checks by square-rooting and cube-rooting back to k.
- Includes common mistakes and three practice questions with revealable answers.

## Formulae

- `area factor = k^2`
- `volume factor = k^3`
- `k = sqrt(area ratio) = cube root of volume ratio`

## Why it is built this way

Public GitHub issue feedback shaped the design, and the reporters are credited here with thanks. No code was copied from those projects; this is an original single-file implementation.

- [mathua/mawa#502](https://github.com/mathua/mawa/issues/502) covers similar figures and scale factors as a named topic, supporting a dedicated solver that separates length, area and volume factors instead of treating them as one number.
- The reverse modes (area ratio and volume ratio back to k) respond to the common confusion between dividing by 2 or 3 and taking roots, which the page checks explicitly.

## Feedback

Please use this repository's Issues page to report unclear steps or practice questions you would like added. Issue reporters who improve the tool will be credited in this README.

## Licence

MIT. See [LICENSE](LICENSE).
