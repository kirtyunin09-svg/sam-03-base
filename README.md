# Руководство оператора — базовый уровень (вариант 12)

## Токены

| Токен | Значение |
|---|---|
| $color-bg | #f5f7fa |
| $color-surface | #ffffff |
| $color-primary | #1f6feb |
| $color-warning | #d97706 |
| $color-danger | #e5484d |
| $color-text | #1f2937 |
| $color-muted | #6b7280 |
| $space-unit | 8px |
| $radius-md | 6px |

## Партиалы

| Файл | Назначение |
|---|---|
| abstracts/_tokens.scss | Переменные |
| base/_reset.scss | Сброс стилей |
| components/_manual.scss | Блок `.manual` |
| components/_warning.scss | Блок `.warning` |

## БЭМ

| Блок | Элементы | Модификаторы |
|---|---|---|
| manual | header, title, subtitle, section, section-title, text, example | title--accent, section--compact |
| warning | icon, text | warning--danger, warning--compact |

## Запуск

```bash
npm install
npm run dev
npm run lint:styles
npm run build
