# res-ipsa.eu (static copy)

Static HTML snapshot of https://res-ipsa.eu, downloaded from the live WordPress site on 2026-12-11.

Deploy: import this repo in Vercel, framework preset "Other", no build command, output directory = repository root.

## Notes

- On the live site /contact/, /fotos/, /de-algarve/ and /de-bb/ returned 404 (broken permalinks); they were rendered straight from WordPress and added here.
- The reservation form on /contact/ (WPForms) will not send anything as static HTML. Replace it with a form service (e.g. Formspree) or a mailto link.
