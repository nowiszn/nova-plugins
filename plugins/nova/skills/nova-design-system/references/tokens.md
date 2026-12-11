# Tokens — UniStudi

Файл `pxJA8RbkgP7kD1Wtx2P8Vg`. Переменные: `figma.importVariableByKeyAsync(key)`; стили: `figma.importStyleByKeyAsync(key)`.
Коллекции (всего 54 переменные: 15 / 21 / 18): Primitives (`28b62a41411f25ec12a67c086cc98639409346e5`), Theme (`14ee6c289426a1d946540c5a689aad176ad8fbbb`, только мод Light), Spacing & Radius (`cfe1ce7e7acfd8a3971025827790f54f78e7d64e`).

## Primitives (в экранах напрямую не использовать)
| Переменная | Ключ | Значение |
|---|---|---|
| blue/50 | `89456ae80825012b6de7fbcbddd4e65f64e6cb46` | #EAF1FF |
| blue/600 | `15c2203918e4212557ec50f7867553b7ee3d1847` | #1B40D9 |
| blue/900 | `704b9874827451ae27f19fcf38af4eddccfcaf70` | #102461 |
| gray/50 | `c665ba6b4fd44baceecb3b90859cb7a2ad37a451` | #F8FAFC |
| gray/100 | `a60735f6e76d6b7de91b85f868b5a5f4122c780b` | #F1F5F9 |
| gray/200 | `1928311ec717357140b7a0f3aa87230b16008e6f` | #E2E8F0 |
| gray/400 | `74dca970a59894baee4f519c7995c0b83b8ed3a3` | #7A8AA0 |
| gray/500 | `31fb10fe495fcfa47aa695aa938144dfd5a7b870` | #64748B |
| gray/600 | `68300db657edccb062804447d26cdd7846c69c58` | #475569 |
| gray/900 | `e9de6204a2944dd53fa36759b778b5f67c1e1f8e` | #0F172A |
| white | `46e8e13b3e2fb3fdfd59b5b87a16e6d3ee40bf7f` | #FFFFFF |
| green/700 | `53041c09893556656729ac283777814171022ac5` | #047857 |
| green/50 | `b621d60e15c188137ae2987b84676f4d8c3e3ae1` | #ECFDF5 |
| red/700 | `786dbaa69aef8ba186eb8cbcc7ded66f4201cf18` | #B91C1C |
| red/50 | `5b2f052e5eee7ccbabfdb662674536253e24d0fe` | #FEF2F2 |

## Theme (алиасы на Primitives)
| Переменная | Ключ | Алиас (hex) | Назначение |
|---|---|---|---|
| accent/default | `3e940b60405adde2f47408d6111eede9d800db0d` | blue/600 (#1B40D9) | Основной акцент: главные кнопки, ссылки, активные элементы |
| accent/tint | `facfebefd5bbeec34bfe6517f84041894d14f40e` | blue/50 (#EAF1FF) | Светлая подложка акцента: вторичные кнопки, теги, hero |
| surface/page | `e698ab52a1bf491592231d669fbf988394be05d7` | gray/50 (#F8FAFC) | Фон страницы |
| surface/card | `c904a05fb72fdd5851bbf898d7f390bbb02aa219` | white (#FFFFFF) | Фон карточек, модалок, полей |
| surface/dark | `f502d39f4cba9043c244302d7e215a74f649bbaa` | blue/900 (#102461) | Тёмный блок: CTA-баннер, PRO-карточка |
| surface/header-row | `87e3d3b19e115852095ad9ec7af60a2ddea79a04` | gray/100 (#F1F5F9) | Строка заголовка таблицы, скелетон |
| text/primary | `1959386d06f38a7d4fb2d95e59ff108b71d1e260` | gray/900 (#0F172A) | Основной текст на surface/page и surface/card |
| text/secondary | `32afa5188b10ebbbc217921d9e755fd0d72b1a16` | gray/600 (#475569) | Вторичный текст, в том числе на accent/tint (6.7:1) |
| text/muted | `e6da30b8cc3992139ed8b4a5bb3a1f39df62a39e` | gray/500 (#64748B) | Подписи и мета-данные на белом (4.8:1) |
| text/on-accent | `431242743de8e68284963edcf80b10e345abb9e4` | white (#FFFFFF) | Текст на accent/default и surface/dark |
| border/default | `f63268b7e4c9514f09274674d5a6f83e913aab0e` | gray/200 (#E2E8F0) | Разделители и рамки карточек |
| border/control | `83952f6e0f04c184417e9d12a7cd9bf418015fda` | gray/400 (#7A8AA0) | Рамка полей ввода и селектов (≥3:1) |
| status/success | `d90d8a8368a821b6964a7bc7c9537f01ccc95493` | green/700 (#047857) | Успех, бесплатный материал |
| status/success-bg | `15b131c73b4c26066d6934f21adc0c35b0aaa42e` | green/50 (#ECFDF5) | Подложка успеха |
| status/error | `ab694980ca317c28d6df7478c27096da5372fa40` | red/700 (#B91C1C) | Текст и значки ошибок (6.5:1) |
| status/error-bg | `21869d38492ae474a0c448db7990fb0ed1b3fa72` | red/50 (#FEF2F2) | Подложка ошибки |

### Добавлены в v1.1.0 (состояния кнопки и фокус)
| Переменная | Ключ | Значение | Назначение |
|---|---|---|---|
| accent/hover | `5ad69b292741276e0f270e46fc5e7cfd5802ef94` | #1736BF | Hover Primary-кнопки |
| accent/pressed | `ccfad950cf630dbbaa939b1b012d0bb7a349264e` | #142E9F | Pressed Primary-кнопки |
| accent/tint-hover | `a81baceee1f05294ba1fd4103c710b09328a06db` | #DCE8FF | Hover Secondary и Ghost |
| accent/tint-pressed | `11b85c2ee96caf763a66c7e96aae09be285d2b47` | #C9DBFF | Pressed Secondary и Ghost |
| border/focus | `33669ef3a7f39e22b5c3671c5bb18e93b328ff0c` | #93B4FF | Кольцо фокуса (клавиатура) |

## Spacing & Radius (FLOAT)
| Переменная | Ключ | Значение |
|---|---|---|
| space/4 | `7fcc4e3f72ebfcc8940a11f3cf0fc5bf8bd1baf6` | 4 |
| space/8 | `cb5d8c375e6730475e74aa228499b2360f6d8a39` | 8 |
| space/12 | `9cd804a7ccd917bf64a7debd39576f8b5f291a3f` | 12 |
| space/16 | `f6d14c341f6eaf81f45640dade3fc4f62756ecb1` | 16 |
| space/24 | `6cf20480867cf5e1180fe422469ae0ba482930a0` | 24 |
| space/32 | `1400856eb0629592c9c0de146765c6e2f22db64a` | 32 |
| space/48 | `b95a4b004858c082c1738e91f66d83ddbeb6280e` | 48 |
| radius/6 | `f081e580eff20c76a24370ae77e4ec65b1d3d86f` | 6 |
| radius/10 | `3ca4b711a67dd04ddb758080dc251ac23e141e99` | 10 |
| radius/16 | `4b99b8e1244ab38b4c9393cc5274ca669120f282` | 16 |
| radius/full | `115c7f2f10325f615d0ddd6237154221946c81bd` | 999 |
| size/control-m | `b5dc2fa1a6248975c665d64df08f59a1bc7d221f` | 44 |
| size/control-l | `3909810af9f2de976d6bbbdd01889354efff1eda` | 48 |

### Добавлены в v1.1.2 (размеры мобильной версии и иконок)
| Переменная | Ключ | Значение | Назначение |
|---|---|---|---|
| size/touch | `3e86e033ecf9cf97f8b09d48c3607143e27ee253` | 44 | Минимальная touch-цель 44×44 |
| size/tabbar | `75b164d56bc5ee7b757729a19fedf6127fe939f5` | 64 | Высота нижней навигации |
| size/icon | `70224f173e2aeac11d1762838062c4d9a523fa4f` | 24 | Сетка иконки 24×24 |
| size/icon-work | `c495aba310d4fe82b7de69bc4ee3fea6981ff7a9` | 20 | Рабочая область иконки 20×20 |
| size/icon-s | `cd5c7650ee2b8c979ded6f73554dee008969b092` | 16 | Малая иконка |

## Текстовые стили (Inter)
| Стиль | Ключ | Шрифт | Размер/интервал |
|---|---|---|---|
| Heading/H1 | `4f8a595b177638740b7e10324409a8f2d3dd2489` | Inter Bold | 40/48 |
| Heading/H2 | `7449a74bd638497725808456be89c9f5f65ce0aa` | Inter Semi Bold | 24/32 |
| Heading/H3 | `13f06036cb20703c866da7d0dcae9a0e271a003a` | Inter Semi Bold | 18/24 |
| Body/L | `079888d11c6409e3209a1bc550fcc2c6a3d0f4a5` | Inter Regular | 16/24 |
| Body/M | `ae92e19e24351b86d00350b2379982e872c5927c` | Inter Regular | 14/20 |
| Label/M | `d30f2e7aeed4121ce75e6124cb703d4719944d29` | Inter Semi Bold | 14/20 |
| Caption | `d1426bd2913d1c7f592ba57a83b895b0ed844e7c` | Inter Regular | 12/16 |

## Эффекты
| Стиль | Ключ | Параметры |
|---|---|---|
| Elevation/Modal | `fbaeac4b8c5f0981d0ceb0a423c8d50e02e06656` | drop shadow x0 y24 blur64 #0F172A 14% |
| Elevation/Card | `2d969746df621f91d975f9f26631b7f59436b28c` | drop shadow x0 y4 blur16 #0F172A 3% |

## Paint-стили
Нет: цвета только через переменные.
