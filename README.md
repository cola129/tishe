# ТИШЕ

![ТИШЕ](kartinki/v-igre.jpg)

Хоррор-мод для Minecraft 1.21.5–1.21.11. Тихий почти ничего не видит, но слышит каждый твой шаг. И он не один.

## Скачать

Файлы лежат в папке [`skachat`](skachat):

| Файл | Кому |
|---|---|
| [tishe.jar](https://github.com/cola129/tishe/raw/main/skachat/tishe.jar) | Одиночная игра или сервер на Fabric |
| [tishe-server-datapack.zip](https://github.com/cola129/tishe/raw/main/skachat/tishe-server-datapack.zip) | Обычный сервер: в папку `world/datapacks` |
| [tishe-server-resourcepack.zip](https://github.com/cola129/tishe/raw/main/skachat/tishe-server-resourcepack.zip) | Обычный сервер: ресурспак для игроков |

## Что нового в 3.1.1

- Монстров стало намного меньше: появляются в темноте, как обычные мобы, и не толпой
- Тихий приходит раз в 20–40 минут, а не каждые 10
- После смерти дневник и камера остаются, а у точки возрождения никто не караулит
- В особняке все двери закрыты, под домом есть фундамент
- Камера снимает только того, кто в кадре
- Телефон звонит тише и замолкает, когда берёшь трубку

## Как поставить

**Fabric.** Поставь [Fabric](https://fabricmc.net/use/) и [Fabric API](https://modrinth.com/mod/fabric-api), потом положи `tishe.jar` в папку `mods`. Если играешь на сервере, мод нужен и на сервере, и у каждого игрока.

**Сервер без модов.** Положи датапак в `world/datapacks`, а в `server.properties` впиши:

```
resource-pack=https://raw.githubusercontent.com/cola129/tishe/main/skachat/tishe-server-resourcepack.zip
resource-pack-sha1=9c70ad794247fbfcfedb37b567f43bbb63f5e6eb
```

## Что внутри

- 11 монстров с именами: одни слышат, другие видят, третьи всё сразу
- шкала шума, шкафы, в которых можно спрятаться, камера для фото монстров
- особняк с хозяевами и добычей
- 49 видов мебели, трофеи, алтарь, 10 артефактов, костяная броня, 5 званий, 31 квест
- кровавая луна каждую восьмую ночь
- Новый год: снег, ёлка, подарки, гирлянды, шапки на монстрах и куранты

![Новый год](kartinki/novyi-god.jpg)
![Развитие](kartinki/razvitie.jpg)
![Мебель](kartinki/mebel.jpg)

## Команды

| Команда | Что делает |
|---|---|
| `/function tishe:kit` | набор охотника |
| `/function tishe:kit_mebel` | вся мебель в сундуках |
| `/function tishe:kit_ng` | всё новогоднее |
| `/function tishe:dom` | построить особняк рядом |
| `/function tishe:boss_now` | позвать Тихого |
| `/function tishe:kuranty` | отсчёт до Нового года, салют и подарки всем |
| `/function tishe:ng_off` | выключить снегопад и подарки |

## Важно

В моде есть кровь и скримеры. Мод меняет текстуры блоков и меню.

Картинки на этой странице сделаны вне игры на тех же моделях и текстурах, что в моде. Модели, текстуры, звуки и логика сделаны с помощью Claude (ИИ).

Лицензия MIT.
