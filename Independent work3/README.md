# Самостоятельная работа №3. Работа с препроцессорами (Sass/Less) и БЭМ

**Дисциплина:** Информационные технологии и программирование
**Студент:** Сапронова Пелагея Дмитриевна
**Группа:** Пиж-б-о-26-1
**Вариант:** 11 (Базовый, Средний, Продвинутый)

## 1. Цель работы
Освоить препроцессор Sass (SCSS), модульную архитектуру стилей, методологию БЭМ, миксины с директивой @content, пользовательские функции, карты и циклы для генерации классов состояний и адаптивной верстки.

## 2. Задание по варианту 11
Реализованы три уровня сложности в отдельных папках:
- `basic/` - Каталог поставщиков и закупок: карточки контрагентов, статусы заявок.
- `medium/` - Панель управления закупками и снабжением: поставщики, тендеры, график поставок.
- `advanced/` - Электронная площадка корпоративных закупок: тендеры, поставщики, контракты, контроль поставок.

## 3. Архитектура SCSS и партиалы

### Базовый уровень (basic)
Один файл `style.scss`, скомпилированный в `style.css`. Использованы: вложенность, символ `&`, переменные SCSS, именование классов по БЭМ.

### Средний уровень (medium)
Модульная структура из 10 партиалов в папках `abstracts/`, `base/`, `components/`:
- `abstracts/_variables.scss`, `_functions.scss`, `_mixins.scss`, `_index.scss`
- `base/_reset.scss`, `_typography.scss`, `_index.scss`
- `components/_card.scss`, `_status.scss`, `_index.scss`
- `main.scss` - точка входа.

### Продвинутый уровень (advanced)
Архитектура из 17 партиалов в четырех слоях:
- `abstracts/` - `_tokens.scss`, `_maps.scss`, `_functions.scss`, `_mixins.scss`, `_index.scss`.
- `base/` - `_reset.scss`, `_typography.scss`, `_index.scss`.
- `layout/` - `_grid.scss`, `_header.scss`, `_sidebar.scss`, `_index.scss`.
- `components/` - `_status.scss`, `_card.scss`, `_tender.scss`, `_contract.scss`, `_index.scss`.
- `main.scss` - точка входа, подключается через `src/main.js` и Vite.

## 4. Реестр токенов и переопределение темы
Все токены (цвета, отступы, размеры шрифтов, радиусы, брейкпоинты) объявлены в `_tokens.scss` с флагом `!default` и подключаются через `@use`. Переопределение темы выполняется объявлением новых значений переменных до подключения `main.scss`.

## 5. Миксины и функции
- Миксин `from($breakpoint)` с `@content` - для подхода Mobile First.
- Миксин `to($breakpoint)` с `@content` - для подхода Desktop First.
- Миксин `grid-container($columns, $gap)` - сеточный контейнер.
- Миксин `card($padding, $radius)` - карточка с параметрами по умолчанию.
- Функции `rem($px)` и `fluid($min, $max)` - перевод в rem и плавный размер через `clamp()`.
- Функция `contrast-color($bg, $light, $dark)` с условием `@if` - автоматический выбор контрастного цвета текста (белый или темный) в зависимости от светлоты фона.

## 6. Генерация классов статусов и модификаторов
Классы статусов (`.status--success`, `.status--warning`, `.status--danger`, `.status--neutral`) сгенерированы циклом `@each` по карте `$statuses`. Цвет текста вычислен функцией `contrast-color()`. В компонентах предусмотрены модификаторы состояния (норма, предупреждение, критично) и размера (компактный, расширенный).

## 7. Фрагмент скомпилированного CSS и пояснение

Пример скомпилированного CSS из среднего и продвинутого уровней:

```css
.suppliers-grid {
  display: grid;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  gap: 16px;
}
@media (min-width: 768px) {
  .suppliers-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
@media (min-width: 1024px) {
  .suppliers-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
.status--success {
  background-color: #16a34a;
  color: #ffffff;
}
.status--warning {
  background-color: #d97706;
  color: #ffffff;
}