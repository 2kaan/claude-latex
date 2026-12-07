<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="LaTeX-render" width="420">
</picture>

[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757)](https://docs.claude.com/en/docs/claude-code/plugins)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](./LICENSE)

</div>

LaTeX math in Claude Code's terminal. Display math is compiled by your own TeX install and drawn as an image, padded to whole terminal cells so it isn't stretched. Inline math is rewritten to Unicode in place, so `$\alpha^2 + \beta_1$` reads as α² + β₁. A formula that fails to compile falls back to Unicode with the LaTeX error under it, and surfaces without inline images, like the desktop app, get Unicode throughout.

## Install

You need a terminal with inline images ([kitty](https://sw.kovidgoyal.net/kitty/), [Ghostty](https://ghostty.org/) or [iTerm2](https://iterm2.com/) 3.5+) and `python3`, `latex`, `dvipng` and ImageMagick 7 (`magick`) on `PATH`:

| System | Packages |
|---|---|
| Arch | `pacman -S python texlive imagemagick` |
| Fedora | `dnf install python3 texlive-scheme-medium texlive-dvipng ImageMagick` |
| macOS | `brew install --cask mactex-no-gui` and `brew install imagemagick` |
| Debian / Ubuntu | `apt install python3 texlive-latex-extra dvipng`, plus ImageMagick 7 (the `imagemagick` package is 6 and has no `magick`) |

Then, in Claude Code 2.1.275 or later:

```text
/plugin install latex-render --marketplace sackaan/claude-latex
```

On older versions, add the marketplace first:

```text
/plugin marketplace add sackaan/claude-latex
/plugin install latex-render@claude-latex
```

## Options

Set with `/config` under the plugin's options.

| Option | Default | Effect |
|---|---|---|
| `scale` | `1` | Size of display math relative to the terminal font. |
| `color` | empty | Hex colour such as `#e6e6e6`. Empty follows the theme (`#e6e6e6` on dark, `#141414` on light). |
| `python` | `python3` | Python 3 executable that runs the renderer. |

## What gets rendered

`$$…$$`, `\[…\]` and the `equation`, `align`, `gather`, `multline`, `flalign`, `alignat`, `eqnarray` and `displaymath` environments (starred or not) become images, without equation numbers. `$…$` and `\(…\)` become Unicode. Anything in code fences or inline code is left alone.

An opening `$` must not be followed by a space, and a closing `$` must not be preceded by a space or followed by a digit. That's what keeps prices and shell variables out.

The preamble loads `amsmath`, `amssymb`, `amsfonts`, `mathtools` and `bm`, plus `physics` and `mathrsfs` when installed.

## Troubleshooting

- **`LaTeX error: …` under a Unicode formula**: the formula didn't compile, and the message is the first error line from `latex`. Usually a macro from a package the preamble doesn't load.
- **`renderer failed: …`**: `render.py` didn't run. Check that the `python` option points at a Python 3 and that `latex`, `dvipng` and `magick` are on `PATH`.
- **`magick failed`**: you have ImageMagick 6. Install 7.
- **Images too big or too small**: adjust `scale`. If they're far off, the terminal isn't reporting its pixel size and the 10×20 fallback is in use.
- **`formula too large`**: the image would be over 255 cells in either direction. Split the formula.
- **Stale images after a TeX update**: the cache is keyed only on formula, colour, scale and cell size. Clear it with `rm -rf ~/.cache/claude-latex-render`.

## License

[GPL-3.0-only](./LICENSE)
