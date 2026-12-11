---
name: nova-design-system
description: "v1.1.2 — Сборка экранов в Figma на дизайн-системе UniStudi (учебная платформа, интерфейс только на казахском): компоненты с ключами (включая мобильные Header/Footer/TabBar, Checkbox, Radio, Tag, Toast), пак иконок 24×24, токены, текстовые стили, состояния кнопок, правила десктопа 1440 и мобильной версии 390 с проверкой 320 px, варианты Free/PRO, состояния Loading/Error, карта экранов и прототипа. Use when building or editing any UniStudi screen, form, modal, sheet, login/register, tariffs, checkout, material upload or cabinet in Figma (desktop or mobile); when choosing a component, color, spacing, radius, text style or button state; when wiring prototype links; when reviewing a UniStudi mockup for consistency. Triggers: «собери экран», «мобильная версия», «добавь кнопку/поле/окно», «UniStudi», «Оқу базасы»."
---

# UniStudi — как собирать макеты (v1.1.2)

Файл: `pxJA8RbkgP7kD1Wtx2P8Vg`, страница `p`. Интерфейс **только на казахском**. Условные цифры (Free 0 ₸ / 5 жүктеу в айына, PRO 1 490 ₸ в месяц, автор 100 ₸ за материал) всегда помечать как «мысал / тұжырымдамалық».

## Справочники
| Файл | Когда открывать |
|---|---|
| references/keys.md | вставляешь компонент (ключи набора и вариантов, node id, текстовые слои) |
| references/tokens.md | цвета, отступы, радиусы, текстовые стили, тени (с ключами) |
| references/icons.md | нужна иконка (пак 24×24 с ключами) |
| references/screens.md | десктопные экраны, потоки прототипа |
| references/mobile-screens-spec.md | мобильные экраны 390 / 320, node-id, Free/PRO, Loading/Error, переходы |
| references/changelog.md | история версий; допиши запись при изменении |

## Железные правила
1. **Только компоненты системы**: копия A (`221:2464`) и фрейм `UniStudi — Компоненты v1.1.2` (`4036:769`). Не рисовать «похожее», не детачить инстансы. Нет компонента — скажи и предложи ближайший.
2. **Никаких сырых значений.** Цвет, отступ, радиус, размер — переменные Theme и Spacing & Radius; текст — текстовые стили Inter. Primitives напрямую не привязывать.
3. **Кнопки.** Один Primary на экран; Secondary и Ghost — второстепенные. Hover и Pressed меняют только оттенок (`accent/hover`, `accent/pressed`, `accent/tint-hover`, `accent/tint-pressed`), тип кнопки не меняют. Focus: кольцо `border/focus` 3 px. Loading: подпись «…» («Кіру…», «Өңделуде…», «Жүктелуде…»), кнопка недоступна. Disabled — состояние, не тип.
4. **Переходы прототипа только по клику.** Реакции «While hovering / pressing / dragging» не использовать (они меняли кнопки сами). Переход NAVIGATE возможен только на **другой** верхнеуровневый кадр. Кнопка без цели — оставить без реакции и пометить в карте.
5. **Один экран — одно состояние** (Default, Loading, Error, Success, Empty). Имя: `UniStudi — Экран · Состояние` (десктоп) и `Mobile / Экран` (мобильный).
6. **Одна тема — Light.** Тёмной темы нет.
7. Текст внутри компонентов меняй на слоях инстанса (`Label`, `Description`, `Selection`); свойств TEXT / BOOLEAN у компонентов нет.

## Компоненты
Button (Primary / Secondary / Ghost / Disabled), Input (Default / Error / Focus / Success / Password), Dropdown (Closed / Open), MaterialCard (Free / Pro), Modal (Login / Register), Alert (Info / Error / Success). Ключи — keys.md.
Добавлено в v1.1.2 (фрейм `4036:769`): Checkbox, Radio, Tag, Toast, Header/Mobile, Footer/Mobile, TabBar (5 состояний). Иконки — локальный пак `UniStudi — Icons (24×24)` (`4026:322`, сетка 24, рабочая область 20; icons.md).
Чего нет (не изображать из фигур, сказать пользователю): Skeleton, Progress, десктопные Header и Footer как компоненты.

## Токены (кратко)
Фон страницы `surface/page`, карточки `surface/card`, тёмный блок `surface/dark`; акцент `accent/default`, подложка `accent/tint`; текст `text/primary`, `text/secondary`, `text/muted`, на акценте `text/on-accent`; рамки `border/default` (карточки), `border/control` (поля ≥3:1); статусы `status/success(-bg)`, `status/error(-bg)`. Правило контраста: `text/muted` только на белом (4.8:1), на `accent/tint` берут `text/secondary`.
Отступы 4 · 8 · 12 · 16 · 24 · 32 · 48, радиусы 6 · 10 · 16 · full, высота контрола 44 (`size/control-m`, touch-цель `size/touch`) или 48 (`size/control-l`); иконка 24 (`size/icon`), рабочая область 20 (`size/icon-work`), TabBar 64 (`size/tabbar`). Текст: H1 40/48, H2 24/32, H3 18/24, Body L 16/24, Body M 14/20, Label M 14/20, Caption 12/16.

## Десктоп 1440
Шапка (логотип, навигация Оқу базасы · Күнтізбе · Q&A · Байланыс, Кіру / Тіркелу или профиль) → контент в контейнере → подвал. Окна (вход, регистрация, «PRO керек») — поверх затемнённого экрана, радиус 16, тень `Elevation/Modal`. Одна кнопка и поле в строке имеют одинаковую высоту.

## Mobile 390 / 320 (v1.1.2)
Страница `Screens (Mobile 390)` (`4037:913`), секции 01–05; подробности и node-id — mobile-screens-spec.md.
- Кадр 390 px, вертикальный auto-layout, фон `surface/page`, минимальная высота 844. Обязательная проверка на **320 px** (секция 05): ничего не обрезается и не выходит за края.
- Шапка `UniStudi/Header/Mobile`, нижняя навигация `UniStudi/TabBar`. Контент в один столбец, отступ 16, интервал 16.
- Кнопки и поля на всю ширину (FILL), высота не меньше **44×44** (`size/control-m`); главное действие внизу блока.
- `Оқу базасы` существует в двух вариантах: **Free** и **PRO**. Для форм и оплаты обязательны состояния **Loading** и **Error** (сообщение под полем должно относиться к этому полю).
- Окно «PRO керек» — нижний лист с радиусом 16 сверху и затемнением `surface/dark` 60 %.
- Карточки тарифов друг под другом: Free (светлая) и PRO (`surface/dark`).
- Цепочка прототипа: Кіру → Кабинет → Тарифтер → PRO төлемі → Жазылым рәсімделді → Оқу базасы · PRO. Весь текст на казахском (в том числе внутри мастер-компонентов).

## Порядок работы
1. Прочитай нужные справочники. 2. Найди узлы по имени (id сохраняются при дубликате, но проверь). 3. Собери экран из компонентов и переменных, подписи на казахском. 4. Поставь переходы по клику на другие кадры. 5. Сделай скриншот ключевого экрана и сверь с правилами: нет сырых HEX, нет детачей, единая высота контролов, текст не обрезан, весь текст на казахском. 6. Допиши changelog.md.
