# Made in Russia

[English](README.md) · **Русский**

<a href="https://github.com/Sanceilaks/made-in-russia-badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg">
    <img alt="Made in Russia" src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg" height="24">
  </picture>
</a>

Минималистичные SVG-бейджи для проектов, созданных в России. Три дизайна, светлая и тёмная темы, никакого API и зависимостей.

## Быстрый старт

Скопируйте эту строку в свой README.md:

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

SVG автоматически подбирает цвета по настройке предпочитаемой цветовой схемы браузера. Если тема GitHub отличается от системной или прокси не передаёт эту настройку, используйте вариант с picture ниже либо фиксированную тему.

## Каталог

| Дизайн | Auto | Dark | Light |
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

## Фиксированная тема

Добавьте суффикс -dark или -light к имени файла. Например:

```markdown
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-dark.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
[![Made in Russia](https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg)](https://github.com/Sanceilaks/made-in-russia-badge)
```

## Переключение темы через HTML

GitHub поддерживает элемент picture в README. Для других дизайнов замените signal на terminal или underline.

```html
<a href="https://github.com/Sanceilaks/made-in-russia-badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg">
    <img alt="Made in Russia" src="https://raw.githubusercontent.com/Sanceilaks/made-in-russia-badge/main/badges/signal-light.svg" height="24">
  </picture>
</a>
```

## Локальное использование

Можно скачать любой SVG из папки [badges](badges/) и хранить его в своём проекте. Все бейджи имеют высоту 24 px, не используют внешние шрифты или ресурсы.

```markdown
![Made in Russia](./assets/signal.svg)
```

## Лицензия

[MIT](LICENSE)
