# adi's resources

A shared collection of fonts, icons, and design tokens for adi.rest and
adidotzip.me projects.

## Contents

| Resource | Location | Use |
| --- | --- | --- |
| Allo | [`Fonts/allo/`](Fonts/allo/) | Primary variable sans-serif font |
| Google Sans Flex Rounded | [`Fonts/gsf/`](Fonts/gsf/) | Rounded display and interface font |
| Material Symbols Rounded | [`Icons/`](Icons/) | Variable and static interface icons |
| M3 theme | [`theme.css`](theme.css) | Light/dark Material 3 Expressive color tokens |

See [Fonts/fonts.md](Fonts/fonts.md) for font weights and copy-ready CSS.

## Quick start

Copy the required files into your project, or load Allo from jsDelivr:

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/gh/adidotzip/resources@main/Fonts/allo/allo.css"
>
```

Then use the family in CSS:

```css
body {
  font-family: "Allo", system-ui, sans-serif;
}
```

For Google Sans Flex Rounded, use the CSS in
[Fonts/fonts.md](Fonts/fonts.md). To use icons, load the variable TTF and render
Material Symbols with an icon font:

```css
@font-face {
  font-family: "Material Symbols Rounded";
  src: url("./Icons/MaterialSymbolsRounded-VariableFont_FILL,GRAD,opsz,wght.ttf");
  font-weight: 100 700;
}

.icon {
  font-family: "Material Symbols Rounded";
  font-variation-settings: "FILL" 0, "wght" 400, "GRAD" 0, "opsz" 24;
}
```

```html
<span class="icon" aria-hidden="true">home</span>
```

## Theme

Import `theme.css` after the Material 3 Svelte styles recommended for the project:

```css
@import "./theme.css";
```

The theme exposes `--m3c-*` custom properties, supports `prefers-color-scheme`
through `light-dark()`, and is intended to follow Material 3 Expressive patterns.

## Usage rules

- Prefer existing project resources instead of downloading another font or icon
  library.
- Use Allo for body and interface text unless a rounded style is specifically
  desired.
- Use the M3 theme variables instead of introducing a separate color palette.
- Include `font-display: swap` and subset or limit assets to the formats needed
  by the target.
- Preserve a font or icon asset's license with redistributions.

## Licenses

- Allo: SIL Open Font License 1.1 ([`Fonts/allo/OFL.txt`](Fonts/allo/OFL.txt)).
- Material Symbols Rounded: Apache License 2.0
  ([`Icons/LICENSE.txt`](Icons/LICENSE.txt)).
- Google Sans Flex Rounded: review the asset's redistribution rights before
  commercial use; no license file is currently included in this repository.
