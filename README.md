# LearnAccess

Find common accessibility issues in learning content. Local HTML inspection, contrast calculator and remediation reports.

Part of OpenLearning Tools, a new collection of independent, local-first utilities. Early release, no adoption or certification claims.

## Try it

[GitHub Pages application](https://aghani801.github.io/open-elearning-accessibility/) (requires Pages deployment) · [Sample HTML](examples/sample.html.txt) · [Automated checks](https://github.com/aghani801/open-elearning-accessibility/actions)

![Workflow diagram](docs/workflow.svg)

## Run locally

From this repository directory, run `python3 -m http.server 8000 --bind 127.0.0.1` and open http://127.0.0.1:8000 in a modern browser. No installation or API key required. Click **Load sample**.

## Features and limitations

- Load or paste HTML; check missing alt attributes, page language and title, unnamed controls, labels, heading jumps, captions declarations, frame titles, positive tabindex, table headers and duplicate IDs. Export findings for remediation.
- Calculate contrast ratios from two solid sRGB colors using WCAG thresholds without rounding before comparisons. [WCAG contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).
- No rendered CSS analysis, script execution, full accessible name computation, keyboard testing or course crawling. Findings require human review. Empty alt may be appropriate. This is not a full WCAG audit or certification.

## Development

Node.js 22 or later: `npm test` and `npm run check`. No runtime dependencies. Input is processed in the browser with restrictive CSP. Export before refreshing. Static source checks are heuristic, not malware certification.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [ROADMAP.md](ROADMAP.md) and [LICENSE](LICENSE) (MIT). Use synthetic examples only. No affiliation with standards bodies.


## Interface preview

![Cropped preview of the locally tested application](docs/preview.webp)
