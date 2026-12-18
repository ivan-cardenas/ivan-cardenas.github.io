# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Ivan Cardenas's personal academic site, published via GitHub Pages on the custom domain `https://ivancardenas.co/` (see `CNAME`; `ivan-cardenas.github.io` redirects to it). Canonical, Open Graph, JSON-LD, `sitemap.xml` and `robots.txt` use the custom domain. It is a static, hand-written site: there is no build step, package manager, linter, or test suite. Edit the files and open them in a browser (or serve the folder with any static server, e.g. `python -m http.server`) to check the result. Pushing to `main` deploys.

## Structure

- `index.html` — the main single-page site (hero, about, research, etc.). Its scroll-reveal, navbar and language-bar behaviour is an inline `<script>` at the bottom of the file.
- `Blog.html`, `Blog/<Category>/*.html`, `Pages/About-me.html`, `Pages/Cartographic-Portfolio.html` — secondary pages. Each page is standalone: the head (GA tag `G-PQ86RGTNRN`, canonical URL, JSON-LD, Open Graph, fonts, Font Awesome) and the navbar/footer are copy-pasted rather than templated. A change to the shared nav or footer has to be repeated in every page. Pages in subfolders use `../` relative paths to the assets.
- `Assets/Style.css` — the shared stylesheet, driven by CSS custom properties in `:root` (warm cream/terracotta palette, Fraunces for display and Source Sans 3 for body). `Assets/blog_style.css` adds blog and article styles on top of it. Images and `.glb` 3D models are in `Assets/`.
- `Presentation/` — a separate scroll-driven WebGL presentation ("CrossTwin"). It is self-contained, with its own CSS under `static/css/` and its own design tokens in `theme.css`, and does not use `Assets/Style.css`. See below.
- `CV/` — gitignored and not part of this repo. CV, cover letters and references live in a separate private repo, cloned into this folder for local use. Never `git add -f` anything from it, because this repo is public and served by GitHub Pages. `Pages/Ivan_Cardenas_CV_2026_2.md` (a CV copy) is ignored for the same reason.
- `components.html` — a leftover Steller template demo page. It references `assets/` paths that don't exist here, and it isn't part of the site.
- `sitemap.xml` and `robots.txt` are maintained by hand. Add a `<url>` entry when you add a public page.

## Presentation architecture

The scene state is a pure function of a single scroll coordinate `u` (stage index plus the fraction through that stage). This is what makes scrolling backwards and reloading mid-page correct.

- `static/js/landing/stages.js` holds the stage definitions, camera keyframes and layer visibility as functions of `u`. It has no Three.js and no DOM code, and it must stay that way.
- `static/js/landing/main.js` maps scroll position to `u` and drives the text panels, rail nav and HUD. The text content lives in `index.html`, so it reads without WebGL or JS. Three.js and GSAP are imported dynamically from jsDelivr CDNs only when WebGL is available.
- `scene.js`, `city.js`, `graph.js` and `plan.js` build the 3D city and its layers. `static/js/presentation.js` is the page's other script.
- Three.js is loaded through an `importmap` in `Presentation/index.html`. Version pins live there and in `main.js` (GSAP).
- `LAST_STAGE` in `stages.js` has to match the number of `.stage` sections in `index.html`. The rail `<nav>` links must also match the section ids.
- Honor `prefers-reduced-motion`: it renders the static `REST` view for each stage.

## Conventions

- Third-party libraries (Font Awesome, Google Fonts, Three.js, GSAP) load from CDNs. Nothing is vendored.
- `index.html` is edited often for job applications.
