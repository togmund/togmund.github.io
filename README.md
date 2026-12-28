# togmunt.github.io

My personal site, written in Blood with [`anomalyco/blood-web`](https://github.com/anomalyco/blood-web).

## Layout

- `site/main.blood` — document shell, `<head>`, navigation, footer, route builders, and the build entrypoint
- `site/content.blood` — homepage content (experience, work, skills, education, projects, hobbies)
- `island/` — Blood `wasm32` islands: the interactive hero ink field and procedural sound toggle
- `site/public/` — static assets copied verbatim to the output (`assets/`, `images/`, resume files)
- `site/vendor/` — pinned blood-web runtime and graphics/audio adapters
- `workspace.blood`, `package.lock` — Blood workspace with pinned `web` and `web_build` dependencies

## Interactions

- The hero background is a WebGL2 ink field driven by a zero-import Blood WASM island. It stirs under the pointer, pulses on click, responds to the light/dark theme, pauses off-screen, and renders a still frame under `prefers-reduced-motion`.
- The speaker button in the nav (off by default, persisted in `localStorage`) enables a quiet synthesized pad loop and soft UI ticks. All sounds are synthesized as PCM in Blood at startup; no audio files are shipped.
- Sections reveal softly on load, the portrait and CTA links have small hover responses, and the nav shows a scroll progress line. All motion respects `prefers-reduced-motion`.

## Build

Requires Blood `0.0.26`, Clang, and `wasm-ld` (for example `brew install llvm` on macOS, or `clang lld` on Debian/Ubuntu):

```sh
curl -fsSL https://blood-lang.org/install.sh | sh -s -- --version 0.0.26
blood pkg lock
blood check --all-errors
mkdir -p target
blood build island.root -o target/hero.wasm --emit cdylib --target wasm32-unknown-unknown --opt z
blood build togmunt_site.main -o target/site-build
./target/site-build dist
```

On macOS with Homebrew LLVM outside `PATH`:

```sh
LLVM_BIN="$(brew --prefix llvm)/bin"
PATH="$LLVM_BIN:$PATH" BLOOD_CC="$LLVM_BIN/clang" \
  blood build island.root -o target/hero.wasm --emit cdylib --target wasm32-unknown-unknown --opt z
```

Preview locally:

```sh
python3 -m http.server 4173 --directory dist
```

Output is written to `dist/` and deployed to GitHub Pages by `.github/workflows/deploy.yml` on pushes to `master`.
