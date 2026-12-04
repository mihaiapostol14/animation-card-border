# Animated Border Card

[![HTML5](https://img.shields.io/badge/HTML5-markup-orange?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-styling-blue?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)

## Preview

A small, dependency-free card demo built with semantic HTML and CSS. It centers a dark content card on a dark page and gives its rounded border a continuously rotating, multicolor gradient with a soft glow.

![Animated border card preview](assets/preview.png)

## How it works

`html/index.html` contains the page metadata and a semantic `<main>` / `<article>` card, with a heading and placeholder paragraph. It loads `css/style.css` and `js/script.js` using paths relative to the HTML file. The JavaScript file currently contains only a placeholder comment; the card and its animation are implemented entirely in CSS.

The stylesheet defines color, typography, spacing, border, shadow, and motion tokens in `:root`, then applies a box-sizing reset and a centered, full-viewport grid layout. The card uses a conic gradient as its border background and a padded inner surface to reveal the border. A blurred `::before` pseudo-element renders the glow. The `@property`-registered `--card-border-angle` custom property rotates from `0deg` to `360deg` in a four-second, linear, infinite CSS animation, applied to both the card and glow.

The CSS also includes a visible `:focus-visible` outline, disables the rotation for users who request reduced motion while retaining a static gradient, and provides a solid-color fallback when conic gradients are unsupported. The document includes a description and theme-color metadata. No framework, package manager, external runtime dependency, or JavaScript interaction is present.

## Project structure

```text
assets/preview.png   Screenshot/preview image
css/style.css        Layout, design tokens, card styling, animation, and fallbacks
html/index.html      Card markup and page metadata
js/script.js         Empty JavaScript placeholder
README.md            Project documentation
```

## Run locally

Open `html/index.html` in a browser. The stylesheet and script references are relative to that file, so the existing directory structure should be kept intact.

## License

No open-source license is currently included. This project is being prepared for future commercial work; no open-source license is granted by this repository.

## Author

[Mihai Apostol](https://github.com/mihaiapostol14)
