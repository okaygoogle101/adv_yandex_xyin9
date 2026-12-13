# yandex_xyin9_v-kazual
Карта-приключение для Counter-Strike 1.6: испытания, паркур, головоломки и секретные комнаты.
**Автор: okay_google. Соавторы: Codex (ИИ-помощник OpenAI), Claude.**

Версия комплекта: **kazual-1.0.0**. Внутренняя версия плагина: **3.46.3**.
Предыдущая версия карты — [v1.0.1](https://github.com/okaygoogle101/adv_yandex_xyin9/releases/tag/v1.0.1) (`adv_yandex_xyin9`), она остаётся доступной и не изменялась.

## Перед установкой
**AMX Mod X 1.9 должен быть уже скачан, установлен в вашу CS 1.6 и работать. В архив карты AMX Mod X не входит. Просто скачать его недостаточно — сначала завершите его установку.**

## Скачать и играть
[Скачать готовый ZIP последней версии](https://github.com/okaygoogle101/adv_yandex_xyin9/releases/latest/download/adv_yandex_xyin9.zip)

**Не скачивайте автоматически созданный GitHub архив Source code для установки игры.** В Assets релиза выберите `adv_yandex_xyin9.zip`.

1. [Установка для новичков](INSTALL_RU.md).
2. [Если что-то не работает](TROUBLESHOOTING_RU.md).
3. [Обновление карты](UPDATE_RU.md).
4. [Описание плагина](PLUGIN_RU.md).

[Исходники kazual-1.0.0](https://github.com/okaygoogle101/adv_yandex_xyin9-source/tree/kazual-1.0.0) · [Релиз исходников](https://github.com/okaygoogle101/adv_yandex_xyin9-source/releases/tag/kazual-1.0.0).
[История изменений](CHANGELOG.md) · [Как готовятся новые версии](RELEASING.md).

## Что изменено в kazual-1.0.0

- Комната 3: урон лазеров **35 HP** вместо 100; вертушка **144 °/с** вместо 216; островки прощают край плитки; светло-серая плитка перекрашена в бургунди, экран затемнён под освещение пола.
- Комната 10: песок возвращает мяч через **1 секунду**; три блока 3-го этапа укорочены и раздвинуты — зигзаг стал проходимее.
- Спрей нельзя нанести на стеклянную дверь из комнаты 2 в комнату 3.

Подробнее — в [CHANGELOG.md](CHANGELOG.md).

## Какой файл куда копировать
Все пути справа начинаются от папки вашей игры `cstrike`.

| Из папки `cstrike` в архиве | Куда в игре |
|---|---|
| `maps/yandex_xyin9_v-kazual.bsp` | `cstrike/maps/yandex_xyin9_v-kazual.bsp` |
| `maps/yandex_xyin9_v-kazual.res` | `cstrike/maps/yandex_xyin9_v-kazual.res` |
| `yx_k_xyin9.wad` | `cstrike/yx_k_xyin9.wad` — прямо в корень cstrike |
| `addons/amxmodx/plugins/yx_k_xyin9.amxx` | `cstrike/addons/amxmodx/plugins/yx_k_xyin9.amxx` |
| Папка `models/yx_xyin9` целиком | `cstrike/models/yx_xyin9` |
| Папка `sprites/yx_xyin9` целиком | `cstrike/sprites/yx_xyin9` |
| Папка `sound/yx_xyin9` целиком, со всеми вложенными папками | `cstrike/sound/yx_xyin9` |
| Все шесть файлов `gfx/env/yx_xyin9*.tga` | `cstrike/gfx/env/` |

Проще всего скопировать **всё содержимое cstrike из архива в cstrike игры** с объединением папок. Не создавайте `cstrike/cstrike` и не переносите файлы моделей/звуков из их подпапок.

Модели, спрайты, звуки и небо общие с v1.0.1 — если старая версия уже установлена, копировать их повторно не нужно.

Затем в `cstrike/addons/amxmodx/configs/plugins.ini` укажите `yx_k_xyin9.amxx`: замените ею строку `yx_xyin9.amxx` или добавьте отдельную, если старой там нет. Два плагина одновременно включать нельзя. Полные шаги — в [инструкции](INSTALL_RU.md).
