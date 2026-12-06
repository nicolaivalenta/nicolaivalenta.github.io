# nicolaivalenta.github.io

Personal site, built with [Eleventy](https://www.11ty.dev/) and deployed to GitHub Pages by `.github/workflows/deploy.yml`.

```sh
npm ci
npm start        # dev server on :8080
npm run build    # static output in _site/
```

- `src/writing/` essays, `src/books/` reading notes (first paragraph = summary, rest = notes).
- Book notes and essays are prepared and published from the Everything app. The previous Astro site is preserved on the `astro-legacy` branch.
