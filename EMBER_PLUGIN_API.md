# Ember Plugin API v1

**Ember 1.9 · MineWorld Alpha 14 · игровой протокол 23**

Версия API плагинов остаётся равной 1. Плагины работают на сервере Ember. Granite запускается без загрузчика плагинов.

## Установка на хостинге

1. Скачайте [Welcome.gd](https://github.com/assasinator200-collab/Ember-Server-Core/releases/download/v1.9/Welcome.gd) или возьмите его из корня `ESC.v1.9.zip`.
2. Остановите сервер и поместите файл в `plugins/Welcome.gd` рядом с папкой мира. Копия в корне архива служит примером и сама не включается.
3. Запустите Ember. Выполните `plugins` и `welcome` в консоли хостинга. В игре введите `/welcome`. При входе игрок также получит личное приветствие.
4. Чтобы поменять текст, остановите сервер, измените `message` в `plugins/Welcome/config.yml` и снова запустите сервер.

Панель может записать одну команду без косой черты в отдельный UTF-8 файл `console/inbox/<id>.cmd`. Давайте каждому файлу уникальное имя. Ответ появится в журнале сервера.

## Первый плагин

Используйте обычный файл GDScript с `extends Node`, без `class_name`. Словарь `PLUGIN` задаёт уникальное имя без разделителей пути, версию, автора, описание и `api_version`. Для совместимости отсутствие поля `api_version` означает v1. Плагин с неподдерживаемой версией API не включается.

```gdscript
extends Node

const PLUGIN = {
    "name": "CampInfo", "version": "1.0", "api_version": 1,
    "author": "MineWorld", "description": "Сколько игроков сейчас в мире"
}
var api

func on_enable(server_api):
    api = server_api
    api.command("camp", "Узнать число игроков", false, _camp)

func _camp(ctx, _args):
    var info = api.server_info()
    api.reply(ctx, "Игроков %d из %d" % [info["players"].size(), info["max_players"]])
```

Сохраните файл как `plugins/CampInfo.gd`. После запуска команда `camp` вернёт число игроков. Обращайтесь к API начиная с `on_enable`. При отключении Ember снимает подписки, удаляет команды и останавливает таймеры. Закройте свои соединения и потоки в `on_disable()`.

## Команды и игроки

- `api_version()` возвращает 1. `log(text)` пишет в журнал с именем плагина.
- `command(name, help, op_only, callback)` регистрирует команду. При `op_only = true` она доступна оператору и консоли. Встроенные имена защищены. В `callback(ctx, args)` передаются словарь с `id` и `who` и массив аргументов. У консоли `id = 0` и `who = "Console"`.
- `reply(ctx, text)` отвечает источнику команды. `tell(player, text)` пишет одному игроку. `broadcast(text)` отправляет сообщение всем.
- `players()` возвращает имена игроков. Доступны `player_pos(player)`, `is_op(player)`, `kick(player, reason)`, `ban(player, reason)`, `teleport(player, Vector3)` и `set_gamemode(player, mode)`. Режимы — `survival` и `creative`.
- `server_info()` возвращает словарь с полями `edition`, `version`, `tps`, `players` и `max_players`.

### Выдача предмета

`give_item(player, item_id, count = 1)` принимает имя живого игрока, который завершил вход, существующий числовой ID и количество от 1 до 64. Например, в обработчике команды с правами оператора можно выдать игроку камень.

```gdscript
func _stone(ctx, args):
    var target = str(args[0]) if not args.is_empty() else str(ctx["who"])
    if target == "Console":
        api.reply(ctx, "Укажите имя игрока.")
    elif api.give_item(target, 3, 16):
        api.reply(ctx, "Выдача отправлена игроку " + target)
    else:
        api.reply(ctx, "Не удалось выдать камень. Проверьте, что игрок вошёл в мир и жив.")
```

Зарегистрируйте обработчик в `on_enable` строкой `api.command("stone", "Выдать 16 камней", true, _stone)`. Значение `true` от `give_item` означает, что ядро приняло выдачу. Оно не подтверждает сохранение инвентаря на диске. При переполнении лишние предметы выпадают по обычным правилам. Для старых версий Ember проверяйте `api.has_method("give_item")`.

## Мир, таймеры и хранение данных

- `world_name()`, `get_block(Vector3i)` и `set_block(Vector3i, block_id)` работают с текущим миром.
- `schedule(seconds, callback, repeat = false)` возвращает таймер. `cancel_schedule(timer)` отменяет задачу.
- `DEFAULT_CONFIG` задаёт начальные значения. `get_config(key, default)`, `set_config(key, value)` и `config_path()` работают с `config.yml`. Поддерживаются строки, числа и логические значения без вложенности.
- `data_path(relative = "")` возвращает путь внутри `plugins/<имя плагина>/`. Абсолютные пути и переходы через `..` отклоняются.

## События

Вызовите `api.on(event, callback)`. Обработчик принимает изменяемый словарь.

| Событие | Поля | Что можно сделать |
| --- | --- | --- |
| `pre_join` | `name`, `ip`, `deny` | Вписать причину в `deny`, чтобы отказать во входе |
| `player_join` | `name`, `id`, `ip` | Отправить приветствие |
| `player_leave` | `name`, `id` | Очистить состояние игрока |
| `chat` | `name`, `id`, `text`, `cancel` | Отменить отправку через `cancel` |
| `block_edit` | `name`, `id`, `cell`, `old`, `new`, `cancel` | Проверить изменение блока |
| `server_start`, `server_stop` | Пустой словарь | Подготовить или сохранить данные |

## Внешние службы и MySQL

Для сетевых запросов доступны средства Godot, включая `HTTPRequest` и `StreamPeerTCP`. Драйвер MySQL поставляет автор плагина. Проверьте разрешения хостинга на исходящие подключения. Выполняйте запросы асинхронно и закрывайте соединение при отключении. Храните реквизиты подключения на сервере отдельно от распространяемого файла плагина.

Устанавливайте только доверенные плагины. Они запускаются с правами серверного процесса. Нативные расширения должны соответствовать ОС и архитектуре сервера.
