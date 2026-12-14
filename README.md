# Job Search HQ

A static, browser-local job search tracker. `index.html` deliberately contains no job records, recruiter details, notes or other personal data. On first launch, choose Restore backup JSON and import your existing backup privately through the application. The imported data stays in localStorage for that browser and origin. Export a fresh backup regularly. Hosting does not synchronize devices or provide authentication. Other scripts running on the same origin may access localStorage; use a dedicated origin and authenticated storage for stronger privacy.

## Hosting

Use a separate GitHub repository. For a public GitHub Pages site, upload only `index.html` and this README. In Settings → Pages, select Deploy from a branch, main, / (root). Do not commit job-search backup files, embedded data, contact details, tokens, or private exports. Private repo visibility does not automatically make a Pages website private.

The app preserves its existing backup and weekly research update format. The new portfolio suggestions use saved job text; they are not a fresh posting check or an automatic fit-score recalculation.
