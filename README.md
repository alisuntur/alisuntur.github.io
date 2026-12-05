# Ali Suntur — Portfolio

Static bilingual career portfolio built with HTML, CSS and JavaScript and hosted on GitHub Pages.

Live site: https://alisuntur.github.io/

## Local preview

From the repository root:

```bash
python -m http.server 8000
```

Open http://localhost:8000. No Node.js build is required.

## Structure

- `index.html`: page content, experience, education and contact.
- `styles.css`: responsive styling and gallery presentation.
- `script.js`: project data, modal/gallery interaction and navigation.
- `assets/`: CV and project images.

Project descriptions distinguish portfolio prototypes, synthetic data and limitations. Private projects do not expose source links. Existing CV and project screenshots are retained.

## Verification

Review project links, mobile navigation, keyboard focus, gallery controls and responsive layout before publishing. Browser rendering and end-to-end interaction tests were not executed for this revision.

## Browser security
A meta Content Security Policy and referrer policy restrict browser resources. External links isolate their opener. Inline styles remain allowed for existing dynamic styling. GitHub Pages response-header controls (including frame-ancestors) are outside this change. The portfolio intentionally remains public. Test rendering, galleries and browser CSP console before publishing.
