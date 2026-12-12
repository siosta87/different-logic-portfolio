# Different Logic | Automation Portfolio

Different Logic builds automations for repetitive business tasks. This portfolio documents how each workflow is designed, what was verified, and how it helps the people who use it.

## Featured project

[DL-001 Customer Intake Automation](projects/dl-001-customer-intake/index.html) shows how an n8n form routes inquiries by budget, records each outcome in Google Sheets, and sends a Gmail reply. The case study includes an interactive walkthrough, redacted spreadsheet previews, and an inactive, sanitized workflow export.

## Preview locally

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/`. The site uses static files and requires no build step or credentials.

## Add a project

1. Create a folder under `projects/` with a short, lowercase, hyphenated name, such as `dl-002-project-name/`.
2. Add an `index.html` case study and its reviewed public assets. Use paths relative to the page. Keep raw exports, credentials, production URLs, customer records, and unredacted images out of the repository.
3. Duplicate a project card in the root `index.html`. Update its project ID, title, summary, image, alt text, and case-study link.
4. Preview the homepage and case study locally on desktop and mobile. Check links, image loading, downloads, and every downloadable JSON file for sensitive content.

## Publish changes

GitHub Pages serves the root of the `main` branch. Review the exact files in your change before merging to `main`, then check the Pages deployment and open the live project page. Keep `.nojekyll` in the repository root so GitHub serves the static files directly.

The Inter font license is included in [assets/Inter-OFL.txt](assets/Inter-OFL.txt).
