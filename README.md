# Curly Mono

A narrow monospace for code by Curly Design. [Version 1.004](https://github.com/Zby9999/curly-mono/releases/tag/v1.004) · [Live specimen](https://curly-mono.vercel.app/)

<img src="images/specimen.png" width="800" alt="Curly Mono in Regular, Medium and SemiBold, with letters, figures and symbols in Regular">

<img src="images/code.png" width="800" alt="A TypeScript sample set in Curly Mono with IDE syntax colours">

Built on [Iosevka](https://github.com/be5invis/Iosevka) by Renzhi Li and [Ioskeley Mono](https://github.com/ahatem/IoskeleyMono) by Ahmed Hatem.

## Files

| File | |
|---|---|
| `fonts/CurlyMono.ttc` | Regular, Medium and SemiBold in one file |
| `fonts/CurlyMono-Regular.ttf` | Regular (400) |
| `fonts/CurlyMono-Medium.ttf` | Medium (500) |
| `fonts/CurlyMono-SemiBold.ttf` | SemiBold (600) |
| `fonts/web/CurlyMono-*.woff2` | The three weights for the web (about 81 KB each) |

Install `CurlyMono.ttc` for all three weights or choose individual `.ttf` files.

## On the web

```css
@font-face {
  font-family: "Curly Mono";
  src: url("fonts/web/CurlyMono-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "Curly Mono";
  src: url("fonts/web/CurlyMono-Medium.woff2") format("woff2");
  font-weight: 500;
  font-display: swap;
}
@font-face {
  font-family: "Curly Mono";
  src: url("fonts/web/CurlyMono-SemiBold.woff2") format("woff2");
  font-weight: 600;
  font-display: swap;
}

code, pre {
  font-family: "Curly Mono", ui-monospace, monospace;
}
```

## Licence

SIL Open Font License 1.1, see [OFL.txt](OFL.txt). "Curly Mono" is a Reserved Font Name: a modified version must use a different name.
