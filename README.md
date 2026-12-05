<p align="center">
  <img src="assets/logo.png" width="168" alt="Ghost List logo">
</p>

<h1 align="center">Ghost List</h1>

<p align="center">
  <b>Тихий игнор-лист для exteraGram</b><br>
  Скрытые пользователи исчезают из списка чатов и больше не звонят, не пишут и не уведомляют.
</p>

<p align="center">
  <a href="https://github.com/121kirillmorti/exteragram-ghost-list/releases/latest">
    <img src="https://img.shields.io/github/v/release/121kirillmorti/exteragram-ghost-list?style=for-the-badge&color=7C6BFF&label=release" alt="Latest release">
  </a>
  <img src="https://img.shields.io/badge/exteraGram-12.5.1%2B-2AABEE?style=for-the-badge" alt="exteraGram 12.5.1+">
  <img src="https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <a href="https://github.com/121kirillmorti/exteragram-ghost-list/releases/latest/download/ghost_list.plugin">
    <img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-ghost_list.plugin-6D5CF5?style=for-the-badge&logo=telegram&logoColor=white" alt="Download ghost_list.plugin">
  </a>
</p>

Плагин-«игнор-лист»: добавляете пользователя в список — и он пропадает из вашей
жизни в клиенте. Его личный чат исчезает из списка чатов, новые сообщения не
появляются, уведомления не приходят, входящие звонки не звонят, статусы
«печатает» и «прочитано» не мелькают.

> Это **клиентский** фильтр, а не блокировка на сервере. Telegram по-прежнему
> доставляет сообщения в аккаунт, поэтому на других устройствах и в веб-версии
> они будут видны. Собеседник не узнаёт, что вы его игнорируете.

## Что нового в 1.1.0

- Открытие скрытого чата блокируется — из списка, поиска и по ссылке.
- Добавлен выбор пользователей из существующих диалогов.
- Экран «Состояние и диагностика»: видно, какие хуки включились, есть
  переустановка хуков и обновление списка.
- Фильтр поиска контактов и резервный UI-фильтр списка чатов.
- Уже открытый скрытый чат закрывается автоматически.

## Что делает

- 🚫 Убирает личный чат из списка чатов, архива и папок.
- 🔇 Не показывает новые сообщения и не сохраняет их в локальную базу.
- 🔕 Не показывает уведомления (в том числе для «коротких» апдейтов и пушей).
- 📵 Не принимает входящие звонки от скрытого пользователя.
- ⌨️ Скрывает «печатает…», «прочитано», черновики и настройки уведомлений.
- 🧹 При добавлении обнуляет счётчик непрочитанного у скрытого чата.
- 🔎 Убирает сообщения скрытых пользователей из результатов поиска.
- 🔒 Не даёт открыть скрытый чат — ни из списка, ни из поиска, ни по ссылке.
- 🧭 Показывает, какие фильтры реально включились (экран «Состояние»).

## Установка

1. Скачайте [`ghost_list.plugin`](https://github.com/121kirillmorti/exteragram-ghost-list/releases/latest/download/ghost_list.plugin)
   из последнего релиза (или `ghost_list.py` из репозитория — это один и тот же файл).
2. Отправьте файл в «Избранное» (Saved Messages) в Telegram.
3. Откройте файл в exteraGram и подтвердите установку плагина.
4. Включите плагин в **exteraGram → Настройки → Плагины**.

Требования: exteraGram **12.5.1+**, SDK плагинов **1.4.4.3+**, Python 3.11
(встроен в exteraGram).

Все версии и файлы — в разделе [Releases](https://github.com/121kirillmorti/exteragram-ghost-list/releases).

## Как пользоваться

### Из профиля

Откройте профиль пользователя → меню (⋮) → **«Ghost List: скрыть / показать»**.
Повторное нажатие возвращает человека обратно.

### Из списка чатов

Долгое нажатие на личный чат → **«Ghost List: скрыть / показать»**.

### Выбором из существующих диалогов

**Настройки плагина → «Выбрать из чатов»** — откроется список людей, с
которыми у вас уже есть переписка (кто писал вам или кому писали вы).
Напротив скрытых стоит `✓`. Нажмите на человека, чтобы скрыть или вернуть его.

### Вручную по ID или @username

**Настройки плагина → «Добавить по ID или @username»** → введите числовой ID
или `@username` → «Добавить в Ghost List».

Там же можно посмотреть список скрытых, убрать любого из них и выключить
блокировку звонков или весь плагин целиком.

## Ограничения (важно)

- **Другие устройства.** Фильтр работает только в этом клиенте. На втором
  телефоне, в Telegram Desktop или веб-версии сообщения будут видны, пока там
  не включён этот же плагин.
- **Сервер.** Сообщения не удаляются и не блокируются на сервере. Это не
  замена штатной блокировке Telegram: собеседник может писать дальше, просто
  вы этого не видите.
- **Звонки.** Устройство не звонит, но для звонящего вызов выглядит как
  «никто не отвечает» — серверный сброс звонка не отправляется.
- **Группы.** В групповых чатах сообщения скрытого пользователя остаются
  видны: скрывается только личный диалог.
- **Секретные чаты.** Новые сообщения из секретного чата со скрытым
  пользователем отфильтровываются, но уже существующий диалог секретного чата
  может остаться в списке.
- **Фоновая работа.** Если exteraGram полностью выгружен из памяти, плагин не
  работает до следующего запуска приложения.

## Если чат всё ещё открывается

1. Откройте **Настройки плагина → «Состояние и диагностика»**.
2. Все пункты должны быть с `✓`. Если есть `✗` — там же нажмите
   **«Переустановить хуки»**.
3. Нажмите **«Обновить список чатов»**.
4. Проверьте, что в списке скрытых есть нужный человек, и перезапустите
   exteraGram.

Счётчики «Отфильтровано» на экране состояния растут, когда фильтр реально
срабатывает. Если они стоят на нуле, а сообщения приходят — пришлите этот
экран разработчику.

## Приватность

Плагин не отправляет данные никуда, кроме одного случая: при добавлении по
`@username` он делает стандартный запрос Telegram `contacts.resolveUsername`,
чтобы получить ID. Список хранится локально в настройках плагина.

## Разработка

`ghost_list.py` — исходник, `ghost_list.plugin` — тот же код для установки.
Файл можно проверить статически:

```bash
python3 -m py_compile ghost_list.py
```

Импорты SDK (`base_plugin`, `client_utils`, `ui.*`, `org.telegram.*`) доступны
только внутри exteraGram, поэтому на десктопе py_compile проверяет только
синтаксис.

## Авторы

- [@kotiktortiktech](https://t.me/kotiktortiktech) — разработка плагина
- [@121kirillmorti](https://github.com/121kirillmorti) — идея и репозиторий

## Лицензия

MIT. Смотрите [LICENSE](LICENSE).

---

# Ghost List for exteraGram (EN)

A client-side ignore list for exteraGram. Add a user and their private chat
disappears from the chat list; their new messages, notifications, typing/read
updates and incoming calls are suppressed on this device. Opening a hidden chat
from the list, search or a link is blocked as well.

**This is not a server-side block.** Telegram still delivers the messages to
your account, so other devices will show them, and the other person is not
notified that you ignore them. Group chats are not affected. If the app is
killed, filtering stops until the next launch.

Install: download `ghost_list.plugin` from the
[latest release](https://github.com/121kirillmorti/exteragram-ghost-list/releases/latest/download/ghost_list.plugin),
send it to Saved Messages, open it in exteraGram and enable the plugin under
**Settings → Plugins**. Add users from their profile menu, from the chat
long-press menu, from **“Choose from chats”** in the plugin settings, or
manually by ID / `@username`.

If a chat still opens, go to **plugin settings → “State & diagnostics”**, make
sure every item is `✓`, then press **“Reinstall hooks”** and **“Refresh chat
list”**.

Requires exteraGram 12.5.1+ and plugin SDK 1.4.4.3+.

Authors: [@kotiktortiktech](https://t.me/kotiktortiktech),
[@121kirillmorti](https://github.com/121kirillmorti). MIT licensed.
