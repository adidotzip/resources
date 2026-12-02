# Fonts

The repository includes two local font families. Both are intended for direct
bundling or use through a CDN.

## Allo

Allo is the primary sans-serif. It includes a variable upright file and
oblique static files for weights 100-900.

| Style | File |
| --- | --- |
| Upright, weight 100-900 | [`allo/fonts/AlloVariable-Round100.woff2`](allo/fonts/AlloVariable-Round100.woff2) |
| Oblique, weight 100-900 | [`allo/fonts/Allo-ThinOblique.woff2`](allo/fonts/Allo-ThinOblique.woff2) through [`Allo-BlackOblique.woff2`](allo/fonts/Allo-BlackOblique.woff2) |

### Use Allo with CSS

Import the complete family stylesheet:

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/gh/adidotzip/resources@main/Fonts/allo/allo.css"
>
```

Or copy [`allo.css`](allo/allo.css) into a project and keep the
[`allo/fonts/`](allo/fonts/) directory beside it.

```css
body {
  font-family: "Allo", system-ui, sans-serif;
}

strong,
b {
  font-weight: 700;
}

em,
i {
  font-style: italic;
}
```

The stylesheet provides optional OpenType helper classes:

```html
<span class="allo-case">Case-sensitive forms</span>
<span class="allo-tnum">12,345.67</span>
<span class="allo-frac">1/2</span>
```

Allo is licensed under SIL Open Font License 1.1. Keep
[`allo/OFL.txt`](allo/OFL.txt) with distributions of the font.

## Google Sans Flex Rounded

Google Sans Flex Rounded is a static-weight rounded family.

| Weight | CSS weight | File |
| ---: | ---: | --- |
| Thin | 100 | [`gsf/GoogleSansRounded-Thin.ttf`](gsf/GoogleSansRounded-Thin.ttf) |
| Extra Light | 200 | [`gsf/GoogleSansRounded-ExtraLight.ttf`](gsf/GoogleSansRounded-ExtraLight.ttf) |
| Light | 300 | [`gsf/GoogleSansRounded-Light.ttf`](gsf/GoogleSansRounded-Light.ttf) |
| Regular | 400 | [`gsf/GoogleSansRounded-Regular.ttf`](gsf/GoogleSansRounded-Regular.ttf) |
| Medium | 500 | [`gsf/GoogleSansRounded-Medium.ttf`](gsf/GoogleSansRounded-Medium.ttf) |
| Bold | 700 | [`gsf/GoogleSansRounded-Bold.ttf`](gsf/GoogleSansRounded-Bold.ttf) |

### Use Google Sans Flex Rounded with CSS

Load [`gsf/gsf.css`](gsf/gsf.css) or import it from jsDelivr:

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/gh/adidotzip/resources@main/Fonts/gsf/gsf.css"
>
```

```css
.rounded {
  font-family: "Google Sans Flex Rounded", "Allo", system-ui, sans-serif;
  font-weight: 500;
}
```

Review the asset's redistribution rights before using it in a commercial
product. This repository does not include a license file for Google Sans Flex
Rounded.

## Usage guidelines

- Prefer Allo for application body text and dense interface labels.
- Use Google Sans Flex Rounded sparingly for friendly display, onboarding, or
  expressive headings.
- Set an appropriate fallback stack for offline or blocked-CDN scenarios.
- Use `font-display: swap` to avoid text being hidden while files load.
- Copy both the CSS and referenced font files together if self-hosting.