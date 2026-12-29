# Playrooms - Русификатор [RU]

Полный перевод **2 396 строк** для `Playrooms` (`v1.2`, под патч Steam `1.0.9`, сборка `27546953`, Windows и Steam Deck): система `Playrooms95`, реплики скрепки Балли, почта, магазин, навыки, 40-колоночный телетекст, Зимнее событие в молле, Адвент-календарь, интеграция Twitch и кириллические шрифты.

## Скачать
**[Скачать русификатор v1.2 (0 .exe, ZIP)](https://github.com/neoru-droid/playrooms-ru/releases/latest)** · **VirusTotal:** [0/58](https://www.virustotal.com/gui/file/13bce90d63719793f0b40e390ad78fbe99d8b0d29eda58c9ca692cf5fb7b6157) · [Все версии](https://github.com/neoru-droid/playrooms-ru/releases) · [Как установить](#установка) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3844623165)

![Playrooms - Русификатор](docs/screenshots/cover_wide.png)

## Установка
1. **Windows (без `.exe`):** закройте игру, распакуйте архив целиком и запустите `Playrooms-RU-Install.bat` -> **«Установить русификатор»**. Если игра установлена не в Steam или в нестандартной папке, выберите её кнопкой **«Обзор...»** в окне установщика.
2. **Steam Deck / Linux:** распакуйте архив целиком и выполните `chmod +x install-steamdeck.sh && ./install-steamdeck.sh`.
3. **Откат:** кнопка **«Вернуть оригинал»** в том же установщике (или `./install-steamdeck.sh --uninstall`) побайтно возвращает исходные файлы игры и не трогает посторонние файлы.

После установки папка игры выглядит так:

```text
Playrooms/
  Playrooms.exe
  Playrooms_Data/
    StreamingAssets/aa/catalog.bin
    StreamingAssets/aa/StandaloneWindows64/
    sharedassets0.assets
    sharedassets2.assets
  ru_backup_orig/
```

## Что внутри v1.2 (под патч 1.0.9)
- Все **2 396 строк**: основная игра (`1 438` строк) и **`958` новых строк** Зимнего события в молле (`Event`, `General`, `Popups`, `Skills`, Адвент-календарь, интеграция Twitch, новые реплики Балли и роботов).
- Кириллица во всех шрифтах игры: `Roboto Condensed` (встроенный динамический fallback 1.0.9), пиксельный `VT323` (`Playrooms95` и телетекст) и заголовочный `Anton`.
- Открытый словарь перевода в [`translations/playrooms_109_ru.json`](translations/playrooms_109_ru.json) под лицензией MIT.

## Скриншоты
<details>
<summary>Открыть игровые кадры (4)</summary>

![Главное меню Playrooms95](docs/screenshots/guide_1_menu.png)
![Настройки игры](docs/screenshots/guide_2_settings.png)
![Экран запуска](docs/screenshots/guide_3_controls.png)
![Игровой процесс](docs/screenshots/guide_4_gameplay.png)

</details>

## Обратная связь

Перевод сделан нейросетью и проверен в игре. Если нашли опечатку, неточный термин или обрезание строки, скиньте скриншот в комментариях под [открытым постом перевода на Boosty](https://boosty.to/cd_tixo/posts/0008f686-0666-4398-a5c7-c8a5b6d26d69?utm_source=github&utm_medium=readme_feedback&utm_campaign=playrooms) (без регистрации на GitHub) или откройте [Issue на GitHub](https://github.com/neoru-droid/playrooms-ru/issues/new?template=translation_fix.md), поправлю.

Правку словаря также можно предложить через Pull Request в `translations/`.

[Страница игры](https://neoru-droid.com/games/playrooms/) · [Релизы](https://github.com/neoru-droid/playrooms-ru/releases) · [MIT](LICENSE) (шрифты: `fonts/FONT_LICENSES.txt`) · Автор: `neoru-droid`

## Другие бесплатные русификаторы

- [Am I Nima](https://github.com/neoru-droid/am-i-nima-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3847378430)
- [Rekindled: Cozy Tavern Life](https://github.com/neoru-droid/rekindled-ru)
- [The Magus Circle](https://github.com/neoru-droid/the-magus-circle-ru)
- [Deleted Wiki: Clean Up the Lost Files](https://github.com/neoru-droid/deleted-wiki-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3842897222)
- [Frontier Tale](https://github.com/neoru-droid/frontier-tale-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840837132)
- [Zombies Aren't Real](https://github.com/neoru-droid/zombies-arent-real-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840725363)
- [We March as One](https://github.com/neoru-droid/we-march-as-one-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840161059)
