# ProofScoop

**Check your whey before you buy it.** ProofScoop is an interactive concept website for Man Matters whey protein that demonstrates how customers could look up a batch, review a sample quality report, compare protein value, explore product flavours, and request a trial sachet.

> **Prototype notice:** This project uses sample batch numbers, sample laboratory results, concept flavours and illustrative packaging. It is not an official Man Matters product or a real certificate of analysis. A production version should display verified results from an accredited laboratory and follow applicable FSSAI requirements.

## Features

- **Batch report lookup:** Enter a batch code or select one of the sample batches to view protein figures and a structured report covering authenticity, contaminants, microbiology, composition, sports safety, and performance/shelf life.
- **Amino-acid spike check:** Demonstrates comparison of nitrogen-test protein with amino-acid-derived protein.
- **Product range explorer:** Switch between whey concentrate and isolate, and browse proposed flavours with concept nutrition and sweetener figures.
- **Protein value calculator:** Adjust price per kilogram and protein percentage to estimate the cost of 25 g of protein, the cost per 30 g scoop, and the price-range position.
- **Market comparison:** Displays illustrative isolate price comparisons and a proposed price.
- **Trial sachet interaction:** Choose a whey type and flavour and submit a local prototype request. The form displays a confirmation but does not store or send data.
- **Responsive and accessible presentation:** Mobile-friendly layout, keyboard focus styles, semantic controls, live result area, and light/dark color-scheme support.

## Run locally

No build tools or dependencies are required. Open `index.html` in a modern browser, or serve the directory with any static web server.

## Deploy with GitHub Pages

1. Push `index.html` and this `README.md` to the repository's `main` branch.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. Wait for the Pages deployment to complete. GitHub will show the published URL in the Pages settings.

## Project files

- `index.html` — original ProofScoop website, preserved as provided.
- `README.md` — project overview, feature list, prototype disclaimer, and deployment notes.

## Technology

HTML5, CSS, and vanilla JavaScript. Google Fonts are loaded externally; the page otherwise runs as a static site.
