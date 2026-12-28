# togmunt.github.io

My personal site, written in Blood with [`anomalyco/blood-web`](https://github.com/anomalyco/blood-web).

## Layout

- `site/main.blood` — document shell, `<head>`, navigation, hero, footer, route builders, and the build entrypoint
- `site/content.blood` — homepage content (experience, work, skills, education, projects, hobbies)
- `site/public/` — static assets copied verbatim to the output (`assets/`, `images/`, resume files)
- `site/vendor/blood-dom.min.js` — pinned blood-web Tier-1 runtime
- `workspace.blood`, `package.lock` — Blood workspace with pinned `web` and `web_build` dependencies

## Build

Requires Blood `0.0.26`:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.26
blood pkg lock
blood check --all-errors
blood build togmunt_site.main -o target/site-build
./target/site-build dist
```

Preview locally:

```sh
python3 -m http.server 4173 --directory dist
```

Output is written to `dist/` and deployed to GitHub Pages by `.github/workflows/deploy.yml` on pushes to `master`.
