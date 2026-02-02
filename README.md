<div align="center">

# MetoBlogTilda

### Пример промпта для AI-агента, генерирующего статьи в Tilda

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Tilda](https://img.shields.io/badge/Platform-Tilda-purple.svg)](https://tilda.cc)

</div>

---

## Проблема

Создание красивых статей в Tilda занимает много времени:
- Ручная вёрстка каждого блока
- Копирование стилей между страницами
- Адаптация под разные устройства
- Одинаковые действия для каждой статьи

## Решение

AI-агент с готовым промптом, который:
- Получает текст статьи (из Google Docs, Notion или просто текстом)
- Анализирует структуру и выбирает компоненты
- Генерирует готовый HTML для вставки в блок T123
- Спрашивает недостающие данные (картинки, категории, видео)

**Результат:** статья готова за минуты, а не часы.

---

## Как использовать

### Вариант 1: Свой AI-чат

1. Скопируйте `AGENT_PROMPT.md` в системный промпт
2. Отправьте текст статьи
3. Вставьте результат в Tilda (блок T123)

### Вариант 2: Готовый агент

<div align="center">

<a href="https://xn--360-5cdysgjxckx.xn--p1ai/c/new?agent_id=agent_QrENFhzLwGpmbsIPSaie7">
  <img src="https://img.shields.io/badge/НЕЙРОНИКА-Попробовать-blueviolet?style=for-the-badge" alt="Попробовать">
</a>

</div>

---

## Что внутри

| Файл | Зачем |
|------|-------|
| `AGENT_PROMPT.md` | Промпт для AI — основа всего |
| `article-template.html` | CSS/JS для Tilda + пример статьи |
| `components.html` | Компоненты для ручного копирования |
| `TEMPLATE.md` | Подробная документация шаблона |

---

## Кастомизация

Это **пример промпта**. Адаптируйте под себя:

- **Другие цвета** — замените `#2154b2` в CSS
- **Другой CTA** — измените тексты кнопок
- **Без сворачивания** — уберите `collapsed` и overlay
- **Свои блоки** — добавьте HTML/CSS в промпт

Подробнее в [TEMPLATE.md](TEMPLATE.md)

---

## Создано с помощью

<div align="center">

<a href="https://нейроника360.рф">
  <img src="https://img.shields.io/badge/НЕЙРОНИКА-Платформа%20AI--агентов-blueviolet?style=for-the-badge" alt="НЕЙРОНИКА">
</a>

<p>Конструктор AI-агентов с кастомными промптами и интеграциями</p>

</div>

---

<div align="center">

MIT License

Made by [dancha24](https://github.com/dancha24)

</div>
