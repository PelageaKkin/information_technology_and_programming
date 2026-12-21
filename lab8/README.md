# Лабораторная работа №8. Работа с препроцессорами (Sass/Less) и БЭМ

**Дисциплина:** Информационные технологии и программирование
**Студент:** Сапронова Пелагея Дмитриевна
**Группа:** Пиж-б-о-26-1
**Вариант:** 11 (Базовый, Средний, Продвинутый)

## 1. Цель работы
Освоить препроцессор Sass (SCSS), модульную архитектуру стилей, методологию БЭМ, миксины с @content, пользовательские функции, карты и циклы для генерации классов состояний и адаптивности.

## 2. Задание (Вариант 11)
Электронная площадка корпоративных закупок: тендеры, поставщики, контракты, контроль поставок.
Реализованы требования всех трех уровней: каталог поставщиков, панель управления закупками, продвинутая SCSS-архитектура из 17 партиалов.

## 3. Архитектура SCSS
Проект разделен на слои:
- abstracts/ - _tokens.scss, _maps.scss, _functions.scss, _mixins.scss, _index.scss.
- base/ - _reset.scss, _typography.scss, _index.scss.
- layout/ - _grid.scss, _header.scss, _sidebar.scss, _index.scss.
- components/ - _card.scss, _status.scss, _tender.scss, _contract.scss, _index.scss.
Точка входа: src/styles/main.scss.

## 4. Реестр токенов и переопределение темы
Все токены (цвета, отступы, размеры шрифтов, радиусы, брейкпоинты) объявлены в _tokens.scss с флагом !default и подключаются через @use. Переопределение темы выполняется путем объявления переменных без !default до подключения main.scss.

## 5. Миксины и пользовательские функции
Реализованы миксины from() (Mobile First) и to() (Desktop First) с директивой @content для медиазапросов, а также миксин сеточного контейнера grid-container() и миксин карточки card() с параметрами по умолчанию.
Функции rem(), fluid() и contrast-color() с условием @if: функция contrast-color() анализирует светлоту фона и возвращает контрастный цвет текста (белый или темный).

## 6. Генерация классов статусов
Классы статусов (.status--success, .status--warning, .status--danger, .status--neutral) сгенерированы циклом @each по карте $statuses, цвет текста вычислен функцией contrast-color().

## 7. Фрагмент скомпилированного CSS и пояснение
Пример скомпилированного CSS:
.suppliers-grid { display: grid; grid-template-columns: repeat(1, minmax(0, 1fr)); gap: 16px; }
@media (min-width: 768px) { .suppliers-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
@media (min-width: 1024px) { .suppliers-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
.status--success { background-color: #16a34a; color: #ffffff; }
.status--warning { background-color: #d97706; color: #111111; }

Пояснение: миксин from() с @content развернулся в медиазапросы @media (min-width: ...) по подходу Mobile First. Цикл @each по карте $statuses создал отдельные классы статусов. Функция contrast-color() с @if автоматически подобрала контрастный цвет текста.

## 8. Проверка и вывод
Проект собирается в Vite с установленным пакетом sass (npm install -D sass), импорт стилей выполнен в main.js через import './styles/main.scss'. В ходе работы освоены препроцессор Sass (@use, @forward), методология БЭМ, миксины с @content, функции, карты и циклы, а также модульная архитектура SCSS.
