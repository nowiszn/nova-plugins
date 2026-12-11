# Component keys — UniStudi

Файл: `pxJA8RbkgP7kD1Wtx2P8Vg` (страница `p`, `0:1`). Источник: копия A, фрейм `UniStudi — Компоненты и Variants` (`221:2464`).
Набор: `figma.importComponentSetByKeyAsync(<ключ набора>)`; вариант: `figma.importComponentByKeyAsync(<ключ варианта>)`.
Внутри самого файла компоненты берутся по node id из таблицы (id сохраняются при дубликате файла).

## Правила
- **Использовать только копию A.** Копия B (`221:5142`) — дубль без экранов, её ключи сюда не вносятся; удалить из файла.
- У каждого набора одно variant-свойство. Состояния кнопки (Hover, Pressed, Focus, Loading) пока не варианты: показаны на странице спецификации и через токены `accent/hover`, `accent/pressed`.
- Мобильные `Header`, `Footer`, `TabBar`, а также Checkbox, Radio, Tag, Toast вынесены в компоненты в v1.1.2 (раздел «Компоненты v1.1.2» ниже). Десктопный Header остаётся обычным фреймом (нет ключа).
- Иконки — локальный пак 24×24 в файле (v1.1.2), см. icons.md.

## Наборы

| Компонент | Node id | Ключ набора | Свойство | Текстовые слои |
|---|---|---|---|---|
| UniStudi/Button | `221:2465` | `7ff4fa46701f29e0fb5cffe749cac6a07df7ccc0` | `Type` | Text layer «Label», иконка «download» (скрывается visible=false) |
| UniStudi/Input | `221:2476` | `fbe2ddc34d613af42ba098f45e8908afca00cb87` | `State` | Text layers «Label», «Description» |
| UniStudi/Dropdown | `221:2507` | `3c2bc5e445598d0a981876103adabbe5d2036296` | `State` | Text layer «Selection» |
| UniStudi/MaterialCard | `221:2531` | `dfd74b79c9dc0ea0d48336c4cba585011a237973` | `Access` | — |
| UniStudi/Modal | `221:2574` | `2a9286be98f1eff501770cfe6fb854e32a5bbbb5` | `Type` | — |
| UniStudi/Alert | `221:2626` | `44442f7f1ff94e02373ba44589c3cd2a4981b8ad` | `State` | Text layer «Description» |

## Варианты

| Компонент | Вариант | Ключ варианта |
|---|---|---|
| UniStudi/Button | `Type=Primary` | `578bd0c496dad65101fbd267b7f94a17261a813d` |
| UniStudi/Button | `Type=Secondary` | `00eaa8f339315413c2ead95f8bae91a8756689fe` |
| UniStudi/Button | `Type=Ghost` | `22eaa6cf882b0a482f4ca8527170ff06dc7d0949` |
| UniStudi/Button | `Type=Disabled` | `ebbab9dcf90c5ea9e47a12324d546f10502f5559` |
| UniStudi/Input | `State=Default` | `414dca0e53ae864f7fe607bf34d3972dd46a1fbe` |
| UniStudi/Input | `State=Error` | `940ebb98e58f272c897990ff5cda64fb1871a660` |
| UniStudi/Input | `State=Focus` | `715df4abdae5b4cc32f0485b96d80a948f066ae0` |
| UniStudi/Input | `State=Success` | `4a1dc275d4fa855ac1caa8ba003abe23013f1aef` |
| UniStudi/Input | `State=Password` | `e6f0bc9c8439b92bd78a6e966ff0cf2bc48d7fcc` |
| UniStudi/Dropdown | `State=Closed` | `22410496c9ebea386cafd714d802f732a53e2226` |
| UniStudi/Dropdown | `State=Open` | `7a64133dbae5925d42f1ee42fedbed3120f04c18` |
| UniStudi/MaterialCard | `Access=Free` | `68111a422c492fad211747232f35890f58fe8c25` |
| UniStudi/MaterialCard | `Access=Pro` | `e1431dc8115f2a94fb2140cda6bfc21ebae139a2` |
| UniStudi/Modal | `Type=Login` | `c8d0fc025be245ff1ac523b30d313231c48162cc` |
| UniStudi/Modal | `Type=Register` | `2d706e8dc5db4ba95179b4bcd14636c47d0a9134` |
| UniStudi/Alert | `State=Info` | `2aac560e98bbd7965c42eb0ef53c1ee8b651c11c` |
| UniStudi/Alert | `State=Error` | `8c6e248f207d627ce35863e9a6ac41eee0cbaaf6` |
| UniStudi/Alert | `State=Success` | `ec0a1899171d4948c033e6e5a314a93c5db7a46a` |

## Компоненты v1.1.2 (фрейм `UniStudi — Компоненты v1.1.2`, `4036:769`, страница `p`)
Мобильные и вспомогательные компоненты; текст по-казахски. Привязаны только к переменным Theme / Spacing & Radius.

### Наборы
| Компонент | Node id | Ключ набора | Свойство | Текстовые слои |
|---|---|---|---|---|
| UniStudi/Checkbox | `4036:783` | `a41f6096c84711f98d3f7eb9149996f3add00479` | `State` | Label |
| UniStudi/Radio | `4036:796` | `5873a8592bf4c112186f149e21c6f6701aba1b62` | `State` | Label |
| UniStudi/Tag | `4036:807` | `db499d2daea1b03069c8cf13e0e2601cd04dfd69` | `Tone` | Label |
| UniStudi/Toast | `4036:822` | `6a20d4fa984cb48b47628fb12cca1b1363bb5aee` | `State` | Description |
| UniStudi/TabBar | `4037:912` | `2a87d3b3c94b7c3304a1493ea67634bf7ddcac65` | `Active` | Label ×5 (Басты, Оқу, Күнтізбе, Q&A, Кабинет) |

### Одиночные компоненты
| Компонент | Node id | Ключ |
|---|---|---|
| UniStudi/Header/Mobile (390×61) | `4037:784` | `33af37727e8b41169507f52247d3e0e562846f6a` |
| UniStudi/Footer/Mobile (390×309) | `4037:789` | `00055a9312970a0e17efb7b5e8e0a961b2162942` |

### Варианты
| Компонент | Вариант | Node id | Ключ варианта |
|---|---|---|---|
| UniStudi/Checkbox | `State=Unchecked` | `4036:772` | `e75ce85bb6b1532d534c49e4720f2cded85c8530` |
| UniStudi/Checkbox | `State=Checked` | `4036:775` | `ee3abf04f8b04f5c351855ed4227809ce230c698` |
| UniStudi/Checkbox | `State=Disabled` | `4036:780` | `5d5631d91edee26a18cc7c732cbe7d189de60d88` |
| UniStudi/Radio | `State=Unselected` | `4036:786` | `5ea8434eda039c19e4a74b6e15e68097f81a3c5e` |
| UniStudi/Radio | `State=Selected` | `4036:789` | `bee4bfefe765687fa1bc62f22cd21542055ff7f0` |
| UniStudi/Radio | `State=Disabled` | `4036:793` | `0e7dbe4c55ebba9c86514185a6c24e11f7c10fd9` |
| UniStudi/Tag | `Tone=Neutral` | `4036:799` | `6b2b05bd27eae9c8712353bd8d23bfb607631dbc` |
| UniStudi/Tag | `Tone=Accent` | `4036:801` | `6d617fabdc0aed1cd4a58e01a3ccd4c9114a0887` |
| UniStudi/Tag | `Tone=Success` | `4036:803` | `e91b7d5a95a53a2b3339ab66074771134056c03d` |
| UniStudi/Tag | `Tone=Error` | `4036:805` | `fe28848213ef2338785c323bdafb4f3814fad9ec` |
| UniStudi/Toast | `State=Info` | `4036:810` | `916ab362d688d33a58719b552f17d5bad7e45457` |
| UniStudi/Toast | `State=Success` | `4036:814` | `8a5739685c8b76cc56bc596c938a472976520d0a` |
| UniStudi/Toast | `State=Error` | `4036:818` | `aaa30ccff8e5ebcdf86ba9a898e9ef5c5898faa2` |
| UniStudi/TabBar | `Active=Home` | `4037:807` | `a6f84a7bf0e55f9b5883c41f7f35033dab1c2f8b` |
| UniStudi/TabBar | `Active=Library` | `4037:828` | `ec1206e019160b4e88fff8e75790f0f09b941b82` |
| UniStudi/TabBar | `Active=Calendar` | `4037:849` | `685d21a48b395541ff20c954b345c67e77432ff6` |
| UniStudi/TabBar | `Active=Chat` | `4037:870` | `cf7166bc3d1e27bac78020901e463bd639e8f082` |
| UniStudi/TabBar | `Active=User` | `4037:891` | `e81285b83dbe5ff0065911f1b8b7297959134beb` |

Логотип в Header/Footer привязан к `accent/default`, `text/on-accent`, `surface/card`. Высота TabBar = `size/tabbar` (64).
