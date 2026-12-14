# Made in Russia

**English** · [Русский](README.ru.md)

<a href="https://github.com/Sanceilaks/made-in-russia-badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg">
    <img alt="Made in Russia" src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg" height="24">
  </picture>
</a>

Minimal SVG badges for projects made in Russia. Three designs, light and dark themes, no API or dependencies.

## Quick start

Copy this line into your README.md:

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

The SVG follows the browser's preferred color scheme. If your GitHub theme differs from the system theme or an image proxy does not expose that preference, use the picture snippet below or a fixed theme.

## Badge gallery

| Design | Auto | Dark | Light |
| --- | --- | --- | --- |
| Signal | ![signal auto](badges/signal.svg) | ![signal dark](badges/signal-dark.svg) | ![signal light](badges/signal-light.svg) |
| Terminal | ![terminal auto](badges/terminal.svg) | ![terminal dark](badges/terminal-dark.svg) | ![terminal light](badges/terminal-light.svg) |
| Underline | ![underline auto](badges/underline.svg) | ![underline dark](badges/underline-dark.svg) | ![underline light](badges/underline-light.svg) |

### Signal

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

### Terminal

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/terminal.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

### Underline

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/underline.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

## Fixed theme

Append -dark or -light to the filename. For example:

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-dark.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

## Theme switching with HTML

GitHub supports the picture element in README files. For other designs, replace signal with terminal or underline.

```html
<a href="https://github.com/Sanceilaks/made-in-russia-badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg">
    <img alt="Made in Russia" src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg" height="24">
  </picture>
</a>
```

## Self-hosting

You can download any SVG from [badges](badges/) and host it in your own project. All badges are 24 px high and use no external fonts or resources.

```markdown
![Made in Russia](./assets/signal.svg)
```

## License

[MIT](LICENSE)
