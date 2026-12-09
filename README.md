# Hawa Azizi — Data Science Portfolio

An independent, white-themed interactive portfolio built with native HTML, CSS, JavaScript and Canvas. No dependencies, build step or backend are required.

## Run locally

Open `index.html` in a modern browser, or run `python -m http.server 8000` in this folder and visit http://localhost:8000.

## Deploy independently

Create a new Git repository for this portfolio. Commit `index.html` and this README, then push to the new remote. For a static hosting service, publish the repository root with `index.html` as the entry point. On Render, choose Static Site, leave the build command empty if allowed (otherwise use `echo Ready`), and set the publish directory to `.`. On GitHub Pages, publish from the root of the main branch. No files or links from another portfolio are needed.

## Experiments

- Ordinary least squares: editable samples, synthetic noise, regression coefficients, residuals and R².
- K-means: nearest-centroid assignments, Lloyd updates, inertia, adjustable k, and seeded initialization.
- Gradient descent: actual gradient updates on a positive-definite quadratic, loss contours, learning rate, convergence and instability.
- PCA: sample covariance, analytic 2×2 eigendecomposition, principal axes, explained variance and orthogonal projections.

All numerical calculations run locally in the browser on synthetic data. This is not a general-purpose ML training backend. The About section describes the project, not unverified personal credentials or employment history.
