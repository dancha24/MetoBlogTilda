<div align="center">

# MetoBlogTilda

### Шаблон статей для Tilda с AI-агентом

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Tilda](https://img.shields.io/badge/Platform-Tilda-purple.svg)](https://tilda.cc)
[![Made with Love](https://img.shields.io/badge/Made%20with-Love-red.svg)](https://github.com/dancha24)

<p align="center">
  <b>Готовый HTML/CSS/JS шаблон для создания красивых статей в Tilda</b><br>
  <i>+ Промпт для AI-агента, который автоматически конвертирует тексты в готовый HTML</i>
</p>

<br>

<a href="https://www.donationalerts.com/r/dancha24">
  <img src="https://img.shields.io/badge/Donate-Support%20Project-orange?style=for-the-badge&logo=buymeacoffee&logoColor=white" alt="Donate">
</a>

</div>

---

## Что внутри

| Файл | Описание |
|------|----------|
| `article-template.html` | Полный пример статьи со всеми компонентами, CSS и JS |
| `components.html` | Отдельные компоненты для быстрого копирования |
| `AGENT_PROMPT.md` | Промпт для AI-агента (GPT, Claude, Gemini) |

---

## Возможности

### Структура статьи
- Хлебные крошки
- Hero-баннер с изображением
- Вводный текст
- Двухколоночная структура (контент + sticky сайдбар)
- Оглавление с плавной прокруткой
- CTA-блок
- Блок "Полезная информация"

### Компоненты

<table>
<tr>
<td width="50%">

**Списки**
- Нумерованный список (01, 02, 03...)
- Список документов с галочками
- Простой список с точками
- Зелёный список (разрешено)
- Красный список (запрещено)

**Информация**
- Карточки со сроками/цифрами
- Блок "Важно" / "Внимание"
- Нумерованные карточки (сетка)

</td>
<td width="50%">

**Интерактив**
- Табы (переключение способов)
- Аккордеон (FAQ)
- Видеоплеер VK + ссылки на YouTube/Rutube/Дзен

**Данные**
- Таблицы с заголовками
- Таблицы с выделенным первым столбцом
- Пошаговые инструкции

</td>
</tr>
</table>

### Адаптивность

| Устройство | Ширина | Особенности |
|------------|--------|-------------|
| Десктоп | 1200px+ | Двухколоночная структура, sticky сайдбар |
| Планшет | 980px | Адаптивная сетка |
| Мобильные | до 640px | Одноколоночная структура, мобильное оглавление |

---

## Быстрый старт

### Вариант 1: Ручная вставка

1. **Создайте блок T123** в Tilda (Другое → HTML-код)

2. **Вкладка CSS** — скопируйте CSS из `article-template.html`
   ```
   /* ========== НАЧАЛО CSS ДЛЯ TILDA ========== */
   ...
   /* ========== КОНЕЦ CSS ДЛЯ TILDA ========== */
   ```

3. **Вкладка HTML** — скопируйте содержимое `<div class="article-wrapper">`

4. **Вкладка JS** — скопируйте JS из `article-template.html`
   ```
   /* ========== НАЧАЛО JS ДЛЯ TILDA ========== */
   ...
   /* ========== КОНЕЦ JS ДЛЯ TILDA ========== */
   ```

### Вариант 2: AI-агент (рекомендуется)

1. Скопируйте содержимое `AGENT_PROMPT.md` в системный промпт AI-чата
2. Отправьте агенту текст статьи или ссылку на Google Docs
3. Получите готовый HTML — скопируйте и вставьте в Tilda

### Вариант 3: Готовый агент в НЕЙРОНИКА (самый быстрый)

<div align="center">

<a href="https://xn--360-5cdysgjxckx.xn--p1ai/c/new?agent_id=agent_QrENFhzLwGpmbsIPSaie7">
  <img src="https://img.shields.io/badge/НЕЙРОНИКА-Попробовать%20агента-blueviolet?style=for-the-badge" alt="Попробовать агента">
</a>

</div>

Агент уже настроен и готов к работе — просто отправьте текст статьи и получите HTML!

> **[НЕЙРОНИКА](https://нейроника360.рф)** — платформа для создания AI-агентов. Собирайте своих агентов с любыми промптами и инструментами.

---

## Компоненты

### Видеоплеер

```html
<div class="video-block">
    <div class="video-player-wrapper">
        <iframe src="https://vk.com/video_ext.php?oid=-GROUP&id=VIDEO&hd=2" 
                title="Видео" allowfullscreen></iframe>
    </div>
    <div class="video-platforms">
        <span class="video-platform-btn active">ВКонтакте</span>
        <a href="YOUTUBE_URL" target="_blank" class="video-platform-btn">YouTube</a>
        <a href="RUTUBE_URL" target="_blank" class="video-platform-btn">Rutube</a>
        <a href="DZEN_URL" target="_blank" class="video-platform-btn">Дзен</a>
    </div>
</div>
```

### Таблица

```html
<div class="article-table-wrapper">
    <table class="article-table">
        <thead>
            <tr>
                <th>Заголовок 1</th>
                <th>Заголовок 2</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Данные</td>
                <td>Данные</td>
            </tr>
        </tbody>
    </table>
</div>
```

### Блок "Важно"

```html
<div class="info-box">
    <div class="info-box-title">Важно</div>
    <p>Текст важной информации.</p>
</div>
```

> Все компоненты с примерами — в файле `components.html`

---

## Цветовая схема

```css
/* Основной синий */
#2154b2

/* Текст */
#1a1a1a, #374151, #64748b

/* Фоны */
#f8fafc, #e8f4fc

/* Акценты */
#22c55e (зелёный)
#ef4444 (красный)  
#f59e0b (жёлтый)
```

---

## AI-агент

Файл `AGENT_PROMPT.md` содержит промпт для автоматической конвертации текстов в HTML.

**Поддерживает:**
- Google Docs (через MCP)
- Notion
- Обычный текст

**Агент умеет:**
- Анализировать структуру статьи
- Выбирать подходящие компоненты
- Генерировать оглавление
- Запрашивать недостающие данные (изображения, категории, видео)

---

## Лицензия

MIT License — используйте свободно в личных и коммерческих проектах.

---

<div align="center">

## Создано с помощью НЕЙРОНИКА

<a href="https://нейроника360.рф">
  <img src="https://img.shields.io/badge/НЕЙРОНИКА-Платформа%20AI--агентов-blueviolet?style=for-the-badge" alt="НЕЙРОНИКА">
</a>

<p>
  <b>Хотите создать своего AI-агента?</b><br>
  Конструктор агентов с кастомными промптами, интеграциями и инструментами
</p>

<a href="https://xn--360-5cdysgjxckx.xn--p1ai/c/new?agent_id=agent_QrENFhzLwGpmbsIPSaie7">
  <b>Попробовать агента MetoBlogTilda</b>
</a>

</div>

---

<div align="center">

### Нравится проект? Поддержите разработку!

<a href="https://www.donationalerts.com/r/dancha24">
  <img src="https://img.shields.io/badge/DonationAlerts-Support-orange?style=for-the-badge&logo=buymeacoffee&logoColor=white" alt="Donate">
</a>

<br><br>

Made with by [dancha24](https://github.com/dancha24)

</div>
