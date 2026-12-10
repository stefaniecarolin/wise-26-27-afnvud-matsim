# Sustainable Transport Systems and Data Science

Course materials for **Current Research Topics: Sustainable Transport Systems and Data Science**, Winter Semester 2026/27. The exercises use the Berlin MATSim scenario to explore simulation outputs and transport patterns.

## Course website

Visit the [published course website](https://stefaniecarolin.github.io/wise-26-27-afnvud-matsim/):

- [Introduction](https://stefaniecarolin.github.io/wise-26-27-afnvud-matsim/01-introduction.html)
- [Data Analysis](https://stefaniecarolin.github.io/wise-26-27-afnvud-matsim/02-data-analysis.html)
- [Quarto Exercise](https://stefaniecarolin.github.io/wise-26-27-afnvud-matsim/quarto-exercise.html)
- [Data Exploration](https://stefaniecarolin.github.io/wise-26-27-afnvud-matsim/03-data-exploration.html)

## Simulation data

Large MATSim output files are not stored in this repository. Download the calibrated 3% Berlin v7.1 run from the [TU Berlin public MATSim repository](https://svn.vsp.tu-berlin.de/repos/public-svn/matsim/scenarios/countries/de/berlin/berlin-v7.1/calibrated-3pct/output/) and follow the instructions in [`output/README.md`](output/README.md).

## Preview and publish

Install [Quarto](https://quarto.org/), then run these commands from the repository root to preview or render the site locally:

```sh
quarto preview
quarto render
```

GitHub Actions renders and publishes the website automatically when changes are pushed to `main`. The workflow is defined in [`.github/workflows/publish.yml`](.github/workflows/publish.yml).
