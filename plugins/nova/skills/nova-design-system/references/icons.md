# Icons — UniStudi Icons (24×24), v1.1.2

Frame `4026:322` · страница `p`. Сетка **24×24**, рабочая область **20×20** (поля 2 px, т.е. контент в диапазоне 2…22). Единый стиль: линейные, цвет только через переменные (в иконках нет сырых fill/stroke). Токены размера: `size/icon` = 24, `size/icon-work` = 20, `size/icon-s` = 16.

Проверка v1.1.2: все 24 компонента 24×24, содержимое внутри 2…22 по обеим осям, несвязанных заливок/обводок — 0.

| Иконка | node-id | key | bbox (x1,y1,x2,y2) |
|---|---|---|---|
| Icon/Action/Send | `4026:325` | `8d71563e42e80aa5d605e940d898f86cf45302e7` | 2,2,22,22 |
| Icon/Action/Plus | `4026:328` | `424af7d240e85443345e6da5b170f9b9a704a15c` | 5,5,19,19 |
| Icon/Action/Upload | `4026:331` | `cb2f511fd8767cfa57cad39c473627b9ed31e605` | 3,3,21,21 |
| Icon/Action/Bookmark | `4026:334` | `4afea28a67ef5205a0b2cda5b3f76a1dc395c7a5` | 5,3,19,21 |
| Icon/Action/Download | `4026:337` | `62eeb302626113af8cf70b77d581b522ba6ee7b8` | 3,3,21,21 |
| Icon/Action/Calendar Plus | `4026:340` | `4f758a36212a77c5a55dfadb5f6c30114bc33d0f` | 3,2,22,22 |
| Icon/Status/Lock | `4026:343` | `9d48771296b1192d9ca34127010a23bb990bf43a` | 3,2,21,22 |
| Icon/Navigation/Arrow Right | `4026:346` | `64e69f267a4ebfec0205e357444a5f8e966c2e4d` | 5,5,19,19 |
| Icon/Navigation/Menu | `4035:822` | `e2d7faaee8677e8a4fbd6893ea08a9dddca02e7f` | 4,6,20,18 |
| Icon/Navigation/Chevron Left | `4035:825` | `76644be68695379df691c59c467bf68bd8adf0e9` | 9,6,15,18 |
| Icon/Navigation/Chevron Right | `4035:828` | `3f413866fd4f69fd22c3a03cfb6a6bc56dfcf97f` | 9,6,15,18 |
| Icon/Navigation/Chevron Down | `4035:831` | `3b06978b734442faba54af53ebc1c67e0f69c669` | 6,9,18,15 |
| Icon/Navigation/Home | `4035:837` | `b1eb8e868a5461d9721ea377da18a26f9cd64c12` | 3,2,21,21 |
| Icon/Navigation/Library | `4035:843` | `b20eb06df843fdc9ed75d99330b791963b5500cb` | 2,3,22,21 |
| Icon/Navigation/Calendar | `4035:851` | `cdbf12f4d0a2fc811727eb73b30e9a145cc6be2e` | 3,2,21,22 |
| Icon/Navigation/Chat | `4035:854` | `f06fb3636c70ad37a56cb2d2f65caf6d168224ed` | 2,3,21,22 |
| Icon/Navigation/User | `4035:860` | `e6fdbd9b8da3ec9dc3fde361df6f69781ca1b74c` | 5,3,19,21 |
| Icon/Action/Close | `4035:866` | `c0e92da52926c757170dbb6c779692b405a1e18f` | 6,6,18,18 |
| Icon/Action/Check | `4035:869` | `53faeb2a2a946ca66409c42e8846a5b2e8ab16a0` | 4,6,20,17 |
| Icon/Action/Search | `4035:875` | `19fae9d8e885db936b817eb79b4953ba195e3f0f` | 3,3,21,21 |
| Icon/Action/Eye | `4035:881` | `826136901411b11b37b371817222366125d2a3e4` | 2,5,22,19 |
| Icon/Status/Info | `4035:888` | `7c4a4ad266601a5a7d93158aca771783e7829909` | 2,2,22,22 |
| Icon/Status/Error | `4035:895` | `f78adc695d99c068f96a7f44338cca63ca88547c` | 2,2,22,22 |
| Icon/Status/Success | `4035:901` | `b52e87d0af9cb8cc04b77de8a307a9b7caf75de4` | 2,2,22,22 |

Импорт: `figma.importComponentByKeyAsync(<ключ>)`. Внутри файла — по node id.

## Устаревшее (до v1.1.2)
В десктопных экранах остались экземпляры из внешней библиотеки: Search (`f7217abcb1f024b0f3761215ce2bf2db1ad7e2fe`), X (`ad15a1e83bc94ff116ff2e922ea3dda2d17cb85f`), Eye (`10b45d00a5cd6f3a67c5ea39cf2331febcd0badd`). Для новых экранов брать иконки из локального пака выше; не рисовать «похожие» из фигур.
