# Ember Server Core

Серверное ядро MineWorld с поддержкой плагинов. Ember 1.8 для Alpha 13, протокол 22.

**[Скачать ESC.v1.8.zip](https://github.com/assasinator200-collab/Ember-Server-Core/releases/download/v1.8/ESC.v1.8.zip)** · [Описание релиза](https://github.com/assasinator200-collab/Ember-Server-Core/releases/tag/v1.8) · [Все версии](https://github.com/assasinator200-collab/Ember-Server-Core/releases)

## Возможности

Выделенный сервер MineWorld с консолью, TPS, списком игроков, белым списком, сохранением мира и загрузкой плагинов. Для сервера без плагинов есть [Granite](https://github.com/assasinator200-collab/Granite-Server-Core).

## Совместимость и установка

Ember 1.8 · MineWorld Alpha 13 для Windows и Android · игровой протокол **22**.

1. Распакуйте архив целиком на Windows x64.
2. Запустите `Ember.exe` или `Start.cmd` для локального управления. Для запуска без окна используйте `Ember.exe --headless -- --autostart`.
3. При обновлении остановите сервер, замените EXE и PCK и снова запустите сервер. Сохраните миры, настройки и папку плагинов.

## Плагины и API

- [Документация Ember Plugin API v1](https://github.com/assasinator200-collab/Ember-Server-Core/releases/download/v1.8/EMBER_PLUGIN_API.md).
- [Пример Welcome.gd](https://github.com/assasinator200-collab/Ember-Server-Core/releases/download/v1.8/Welcome.gd). Поместите файл в каталог `plugins` и перезапустите сервер. Проверьте загрузку через `plugins` и вызовите `welcome`.
- API предоставляет команды, события, таймеры, настройки, работу с игроками и блоками, выдачу предметов через `give_item`.

## Консоль и хостинг

Панель может отправлять команды через stdin или `console/inbox` и читать состояние из `status.json`. Примеры команд: `help`, `list`, `tps`, `save`, `plugins`. [Панель EmberHost](https://emberhost.saldecraft.ru/)

## Проекты MineWorld

[Игра для Windows](https://github.com/assasinator200-collab/MineWorld) · [Лаунчер](https://github.com/assasinator200-collab/MineWorld-Launcher) · [Android](https://github.com/assasinator200-collab/MineWorld-Mobile) · [Granite](https://github.com/assasinator200-collab/Granite-Server-Core) · [Ember](https://github.com/assasinator200-collab/Ember-Server-Core)

## Обратная связь

[Сообщить об ошибке](https://github.com/assasinator200-collab/Ember-Server-Core/issues). Укажите версию, платформу и шаги воспроизведения. Если есть журнал или скриншот, приложите его.