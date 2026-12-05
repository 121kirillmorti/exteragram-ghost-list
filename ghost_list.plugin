# Ghost List — client-side "ignore" list for exteraGram.
#
# Hides chosen users from the chat list, suppresses their messages,
# notifications, typing/read updates and incoming calls.
#
# WARNING: this is a client-side filter. Telegram servers still deliver
# the messages to your account, so other devices/clients will see them.
# The filter also does not tell the other side that you blocked them.
#
# SPDX-License-Identifier: MIT

import json
import threading
import traceback
from typing import Any, List

from base_plugin import (
    BasePlugin,
    HookResult,
    HookStrategy,
    MenuItemData,
    MenuItemType,
)
from ui.settings import Divider, Header, Input, Switch, Text
from android_utils import log, run_on_ui_thread
from client_utils import (
    get_last_fragment,
    get_messages_controller,
    get_notification_center,
    get_user_config,
    send_request,
)
from hook_utils import find_class
from java import jboolean, jint, jlong
from java.lang import Integer as JInteger, Long as JLong, System
from java.util import ArrayList
from org.telegram.messenger import NotificationCenter
from org.telegram.tgnet import TLRPC

try:
    from ui.alert import AlertDialogBuilder  # pyright: ignore[reportMissingImports]
except Exception:
    AlertDialogBuilder = None

try:
    from ui.bulletin import BulletinHelper  # pyright: ignore[reportMissingImports]
except Exception:
    BulletinHelper = None

__id__ = "ghost_list"
__name__ = "Ghost List"
__description__ = (
    "Скрытые пользователи не появляются в списке чатов и не присылают "
    "сообщения, уведомления, звонки. Добавление — из профиля, меню чата "
    "или по ID/@username."
)
__author__ = "@121kirillmorti"
__version__ = "1.0.0"
__icon__ = "exteraPlugins/1"
__app_version__ = ">=12.5.1"
__sdk_version__ = ">=1.4.4.3"

DIALOG_REQUESTS = (
    "TL_messages_getDialogs",
    "TL_messages_getPeerDialogs",
    "TL_messages_getPinnedDialogs",
)
SEARCH_REQUESTS = (
    "TL_messages_search",
    "TL_messages_searchGlobal",
)
PRIVATE_MESSAGE_UPDATES = (
    "TL_updateNewMessage",
    "TL_updateEditMessage",
    "TL_updateNewScheduledMessage",
)
PEER_UPDATES = (
    "TL_updateReadHistoryInbox",
    "TL_updateReadHistoryOutbox",
    "TL_updateDraftMessage",
    "TL_updateNotifySettings",
    "TL_updatePeerSettings",
    "TL_updateStory",
    "TL_updateReadStories",
    "TL_updateDialogPinned",
)


def _safe_int(value, default=0):
    try:
        if value is None:
            return default
        return int(value)
    except Exception:
        return default


def _peer_user_id(peer):
    return _safe_int(getattr(peer, "user_id", 0) if peer is not None else 0)


class GhostListPlugin(BasePlugin):
    _hidden = {}
    _gen = 0
    _enabled = True
    _suppress_calls = True
    _dlg_cache = {}
    _unhooks = []
    _update_hook_on = False
    _lock = threading.RLock()

    # ------------------------------------------------------------------ setup

    def on_plugin_load(self):
        self._lock = threading.RLock()
        self._hidden = {}
        self._gen = 0
        self._dlg_cache = {}
        self._unhooks = []
        self._update_hook_on = False
        self._enabled = bool(self.get_setting("enabled", True))
        self._suppress_calls = bool(self.get_setting("suppress_calls", True))
        self._load_hidden()

        self._install_java_hooks()
        self._sync_update_hook()

        for name in DIALOG_REQUESTS + SEARCH_REQUESTS:
            try:
                self.add_hook(name)
            except Exception:
                self.log("cannot register hook %s: %s" % (name, traceback.format_exc()))

        try:
            self.add_menu_item(
                MenuItemData(
                    menu_type=MenuItemType.PROFILE_ACTION_MENU,
                    text="Ghost List: скрыть / показать",
                    on_click=self._on_profile_menu,
                    item_id="ghost_list_profile",
                    icon="msg_settings",
                    subtext="Не получать сообщения, звонки и уведомления",
                    priority=10,
                )
            )
            self.add_menu_item(
                MenuItemData(
                    menu_type=MenuItemType.CHAT_ACTION_MENU,
                    text="Ghost List: скрыть / показать",
                    on_click=self._on_chat_menu,
                    item_id="ghost_list_chat",
                    icon="msg_settings",
                    subtext="Убрать личный чат из списка",
                    priority=10,
                )
            )
        except Exception:
            self.log("cannot add menu items: %s" % traceback.format_exc())

        self.log("loaded, hidden users: %d" % len(self._hidden))

    def on_plugin_unload(self):
        for unhook in self._unhooks:
            try:
                self.unhook_method(unhook)
            except Exception:
                pass
        self._unhooks = []
        self._dlg_cache.clear()

    # -------------------------------------------------------------- persisted

    def _load_hidden(self):
        raw = self.get_setting("hidden_users", "{}")
        data = {}
        try:
            if isinstance(raw, str) and raw.strip():
                data = json.loads(raw)
            elif isinstance(raw, dict):
                data = raw
        except Exception:
            data = {}
        result = {}
        for key, value in (data or {}).items():
            uid = _safe_int(key, 0)
            if uid:
                result[uid] = str(value) if value else str(uid)
        self._hidden = result

    def _dump_hidden(self):
        return json.dumps(
            {str(uid): name for uid, name in self._hidden.items()},
            ensure_ascii=False,
        )

    def _my_id(self, account=None):
        try:
            return _safe_int(get_user_config(account).getClientUserId())
        except Exception:
            return 0

    # ------------------------------------------------------------- java hooks

    def _install_java_hooks(self):
        self._install_get_dialogs_hook()
        self._install_update_interface_hook()
        self._install_process_new_messages_hook()
        self._install_put_messages_hook()

    def _install_get_dialogs_hook(self):
        try:
            cls = find_class("org.telegram.messenger.MessagesController")
            if cls is None:
                return
            method = cls.getDeclaredMethod("getDialogs", jint)
            method.setAccessible(True)
            unhook = self.hook_method(method, after=self._hook_get_dialogs)
            if unhook is not None:
                self._unhooks.append(unhook)
        except Exception:
            self.log("getDialogs hook failed: %s" % traceback.format_exc())

    def _install_update_interface_hook(self):
        try:
            cls = find_class("org.telegram.messenger.MessagesController")
            if cls is None:
                return
            method = cls.getDeclaredMethod(
                "updateInterfaceWithMessages", jlong, ArrayList, jint
            )
            method.setAccessible(True)
            unhook = self.hook_method(method, before=self._hook_update_interface)
            if unhook is not None:
                self._unhooks.append(unhook)
        except Exception:
            self.log("updateInterfaceWithMessages hook failed: %s" % traceback.format_exc())

    def _install_process_new_messages_hook(self):
        try:
            cls = find_class("org.telegram.messenger.NotificationsController")
            if cls is None:
                return
            unhooks = self.hook_all_methods(
                cls, "processNewMessages", before=self._hook_process_new_messages
            )
            if unhooks:
                self._unhooks.extend(unhooks)
        except Exception:
            self.log("processNewMessages hook failed: %s" % traceback.format_exc())

    def _install_put_messages_hook(self):
        try:
            cls = find_class("org.telegram.messenger.MessagesStorage")
            if cls is None:
                return
            unhooks = self.hook_all_methods(
                cls, "putMessages", before=self._hook_put_messages
            )
            if unhooks:
                self._unhooks.extend(unhooks)
        except Exception:
            self.log("putMessages hook failed: %s" % traceback.format_exc())

    # ----------------------------------------------------------- java filters

    def _hook_get_dialogs(self, param):
        try:
            if not self._enabled or not self._hidden:
                return
            result = param.getResult()
            if result is None:
                return
            size = _safe_int(result.size())
            if size == 0:
                return
            folder = _safe_int(param.args[0])
            # Different accounts have different folder lists, and the identity
            # hash also changes when the list object itself is replaced.
            try:
                list_id = _safe_int(System.identityHashCode(result))
            except Exception:
                list_id = id(result)
            # hashCode() keeps the cache honest when the list is reordered
            # (new message moves a dialog to the top, pinned dialogs change, etc.).
            signature = (size, _safe_int(result.hashCode()), self._gen)
            key = (folder, list_id)
            cached = self._dlg_cache.get(key)
            if cached is not None and cached[0] == signature:
                filtered = cached[1]
            else:
                if len(self._dlg_cache) > 32:
                    self._dlg_cache.clear()
                filtered = ArrayList()
                for index in range(size):
                    dialog = result.get(index)
                    if not self._is_hidden_dialog_id(_safe_int(dialog.id)):
                        filtered.add(dialog)
                self._dlg_cache[key] = (signature, filtered)
            if _safe_int(filtered.size()) != size:
                param.setResult(ArrayList(filtered))
        except Exception:
            self.log("getDialogs filter error: %s" % traceback.format_exc())

    def _hook_update_interface(self, param):
        try:
            if not self._enabled or not self._hidden:
                return
            dialog_id = _safe_int(param.args[0])
            if not self._is_hidden_dialog_id(dialog_id):
                return
            messages = param.args[1]
            if messages is None or messages.size() == 0:
                return
            for index in range(messages.size()):
                message = messages.get(index)
                if message is not None and not message.isOut():
                    param.setResult(False)
                    return
        except Exception:
            self.log("updateInterfaceWithMessages filter error: %s" % traceback.format_exc())

    def _hook_process_new_messages(self, param):
        try:
            if not self._enabled or not self._hidden:
                return
            messages = param.args[0]
            if messages is None:
                return
            for index in range(messages.size() - 1, -1, -1):
                message = messages.get(index)
                if message is None:
                    continue
                if self._is_hidden_dialog_id(_safe_int(message.getDialogId())):
                    messages.remove(index)
        except Exception:
            self.log("processNewMessages filter error: %s" % traceback.format_exc())

    def _hook_put_messages(self, param):
        try:
            if not self._enabled or not self._hidden:
                return
            messages = param.args[0]
            if not isinstance(messages, ArrayList):
                return
            for index in range(messages.size() - 1, -1, -1):
                message = messages.get(index)
                if message is None:
                    continue
                try:
                    if message.out:
                        continue
                except Exception:
                    pass
                if self._is_hidden_dialog_id(self._message_dialog_id(message)):
                    messages.remove(index)
        except Exception:
            self.log("putMessages filter error: %s" % traceback.format_exc())

    def _message_dialog_id(self, message):
        try:
            dialog_id = _safe_int(getattr(message, "dialog_id", 0))
            if dialog_id:
                return dialog_id
        except Exception:
            pass
        try:
            peer = getattr(message, "peer_id", None)
            if peer is None:
                return 0
            user_id = _safe_int(getattr(peer, "user_id", 0))
            if user_id:
                return user_id
            chat_id = _safe_int(getattr(peer, "chat_id", 0))
            if chat_id:
                return -chat_id
            channel_id = _safe_int(getattr(peer, "channel_id", 0))
            if channel_id:
                return -channel_id
        except Exception:
            pass
        return 0

    # ------------------------------------------------------------ update hook

    def _sync_update_hook(self):
        try:
            if self._hidden and not self._update_hook_on:
                self.add_hook("TL_update", True)
                self._update_hook_on = True
            elif not self._hidden and self._update_hook_on:
                self.remove_hook("TL_update")
                self._update_hook_on = False
        except Exception:
            self.log("cannot sync update hook: %s" % traceback.format_exc())

    def on_update_hook(self, update_name: str, account: int, update: Any) -> HookResult:
        if not self._enabled or not self._hidden:
            return HookResult()
        try:
            user_id = self._update_user_id(update_name, account, update)
            if user_id and user_id in self._hidden:
                return HookResult(strategy=HookStrategy.CANCEL)
        except Exception:
            self.log("update filter error (%s): %s" % (update_name, traceback.format_exc()))
        return HookResult()

    def _update_user_id(self, update_name, account, update):
        if update_name in PRIVATE_MESSAGE_UPDATES:
            return _peer_user_id(getattr(update.message, "peer_id", None))
        if update_name in PEER_UPDATES:
            return _peer_user_id(getattr(update, "peer", None))
        if update_name in ("TL_updateShortMessage", "TL_updateUserTyping"):
            return _safe_int(getattr(update, "user_id", 0))
        if update_name == "TL_updateNewEncryptedMessage":
            return self._encrypted_user_id(
                account, _safe_int(getattr(update.message, "chat_id", 0))
            )
        if update_name in (
            "TL_updateEncryptedChatTyping",
            "TL_updateEncryptedMessagesRead",
        ):
            return self._encrypted_user_id(
                account, _safe_int(getattr(update, "chat_id", 0))
            )
        if update_name == "TL_updatePhoneCall":
            if not self._suppress_calls:
                return 0
            phone_call = getattr(update, "phone_call", None)
            if phone_call is None:
                return 0
            class_name = phone_call.getClass().getSimpleName()
            if class_name in ("TL_phoneCallRequested", "TL_phoneCallWaiting"):
                return _safe_int(getattr(phone_call, "admin_id", 0))
            return 0
        return 0

    def _encrypted_user_id(self, account, chat_id):
        if not chat_id:
            return 0
        try:
            chat = get_messages_controller(account).getEncryptedChat(JInteger(chat_id))
            if chat is None:
                return 0
            me = self._my_id(account)
            admin_id = _safe_int(getattr(chat, "admin_id", 0))
            participant_id = _safe_int(getattr(chat, "participant_id", 0))
            if admin_id and admin_id != me:
                return admin_id
            if participant_id and participant_id != me:
                return participant_id
        except Exception:
            pass
        return 0

    # -------------------------------------------------------- request filters

    def post_request_hook(
        self, request_name: str, account: int, response: Any, error: Any
    ) -> HookResult:
        if error is not None or response is None:
            return HookResult()
        if not self._enabled or not self._hidden:
            return HookResult()
        changed = False
        try:
            if request_name in DIALOG_REQUESTS:
                changed = self._filter_dialogs_list(
                    getattr(response, "dialogs", None)
                ) or changed
            if request_name in SEARCH_REQUESTS:
                changed = self._filter_messages_list(
                    getattr(response, "messages", None)
                ) or changed
        except Exception:
            self.log("response filter error (%s): %s" % (request_name, traceback.format_exc()))
        if changed:
            return HookResult(strategy=HookStrategy.MODIFY, response=response)
        return HookResult()

    def _filter_dialogs_list(self, dialogs):
        if dialogs is None:
            return False
        changed = False
        for index in range(dialogs.size() - 1, -1, -1):
            dialog = dialogs.get(index)
            if dialog is not None and self._is_hidden_dialog_id(_safe_int(dialog.id)):
                dialogs.remove(index)
                changed = True
        return changed

    def _filter_messages_list(self, messages):
        if messages is None:
            return False
        changed = False
        for index in range(messages.size() - 1, -1, -1):
            message = messages.get(index)
            if message is not None and self._is_hidden_dialog_id(
                self._message_dialog_id(message)
            ):
                messages.remove(index)
                changed = True
        return changed

    # -------------------------------------------------------------- utilities

    def _is_hidden_dialog_id(self, dialog_id):
        return bool(dialog_id) and dialog_id in self._hidden

    def _lookup_name(self, user_id, account=None):
        try:
            user = get_messages_controller(account).getUser(JLong(_safe_int(user_id)))
            if user is not None:
                first = str(getattr(user, "first_name", "") or "").strip()
                last = str(getattr(user, "last_name", "") or "").strip()
                username = str(getattr(user, "username", "") or "").strip()
                full = " ".join(part for part in (first, last) if part).strip()
                if full:
                    return full + (" (@" + username + ")" if username else "")
                if username:
                    return "@" + username
        except Exception:
            pass
        return str(user_id)

    def _notify_dialogs_changed(self):
        def task():
            try:
                get_notification_center().postNotificationName(
                    NotificationCenter.dialogsNeedReload
                )
            except Exception:
                pass

        run_on_ui_thread(task)

    def _reset_unread(self, user_id):
        def task():
            try:
                dialog = get_messages_controller().dialogs_dict.get(
                    _safe_int(user_id)
                )
                if dialog is not None:
                    for field in (
                        "unread_count",
                        "unread_mentions_count",
                        "unread_reactions_count",
                        "unread_poll_votes_count",
                    ):
                        try:
                            setattr(dialog, field, 0)
                        except Exception:
                            pass
                get_notification_center().postNotificationName(
                    NotificationCenter.dialogsNeedReload
                )
            except Exception:
                pass

        run_on_ui_thread(task)

    def _bulletin(self, text, kind="info"):
        if BulletinHelper is None:
            self.log(text)
            return
        try:
            if kind == "success":
                BulletinHelper.show_success(text)
            elif kind == "error":
                BulletinHelper.show_error(text)
            else:
                BulletinHelper.show_info(text)
        except Exception:
            self.log(text)

    # ------------------------------------------------------------ actions

    def _add_hidden(self, user_id, name="", reload=False):
        user_id = _safe_int(user_id)
        if user_id <= 0:
            self._bulletin("Нужен ID пользователя или @username", "error")
            return False
        with self._lock:
            self._hidden[user_id] = name or str(user_id)
            self._gen += 1
            payload = self._dump_hidden()
        self._dlg_cache.clear()
        self.set_setting("hidden_users", payload, reload_settings=reload)
        self._sync_update_hook()
        self._reset_unread(user_id)
        self._notify_dialogs_changed()
        return True

    def _remove_hidden(self, user_id, reload=False):
        user_id = _safe_int(user_id)
        with self._lock:
            self._hidden.pop(user_id, None)
            self._gen += 1
            payload = self._dump_hidden()
        self._dlg_cache.clear()
        self.set_setting("hidden_users", payload, reload_settings=reload)
        self._sync_update_hook()
        self._notify_dialogs_changed()

    def _toggle_user(self, account, user_id, name=None):
        user_id = _safe_int(user_id)
        if user_id <= 0:
            self._bulletin("Не удалось определить пользователя", "error")
            return
        if user_id == self._my_id(account):
            self._bulletin("Нельзя скрыть самого себя", "error")
            return
        display = name or self._lookup_name(user_id, account)
        if user_id in self._hidden:
            self._remove_hidden(user_id, reload=True)
            self._bulletin("%s снова виден" % display, "info")
        else:
            self._add_hidden(user_id, display, reload=True)
            self._bulletin("%s скрыт" % display, "success")

    def _display_name_from_context(self, context, account):
        for key in ("user", "chat"):
            entity = context.get(key)
            if entity is not None:
                first = str(getattr(entity, "first_name", "") or "").strip()
                last = str(getattr(entity, "last_name", "") or "").strip()
                title = str(getattr(entity, "title", "") or "").strip()
                username = str(getattr(entity, "username", "") or "").strip()
                full = " ".join(part for part in (first, last) if part).strip()
                name = full or title
                if name:
                    return name + (" (@" + username + ")" if username else "")
                if username:
                    return "@" + username
        return None

    def _on_profile_menu(self, context):
        try:
            account = _safe_int(context.get("account"))
            user_id = _safe_int(context.get("userId"))
            if not user_id:
                user_id = _safe_int(context.get("user_id"))
            name = self._display_name_from_context(context, account)
            self._toggle_user(account, user_id, name)
        except Exception:
            self.log("profile menu error: %s" % traceback.format_exc())

    def _on_chat_menu(self, context):
        try:
            account = _safe_int(context.get("account"))
            dialog_id = _safe_int(context.get("dialog_id"))
            if not dialog_id:
                dialog_id = _safe_int(context.get("dialogId"))
            if dialog_id <= 0:
                self._bulletin("Это не личный чат", "error")
                return
            name = self._display_name_from_context(context, account)
            self._toggle_user(account, dialog_id, name)
        except Exception:
            self.log("chat menu error: %s" % traceback.format_exc())

    # -------------------------------------------------------------- settings

    def _on_enabled_change(self, value):
        self._enabled = bool(value)
        self._dlg_cache.clear()
        self._sync_update_hook()
        self._notify_dialogs_changed()

    def _on_calls_change(self, value):
        self._suppress_calls = bool(value)

    def _confirm_remove(self, user_id, name):
        user_id = _safe_int(user_id)
        fragment = None
        try:
            fragment = get_last_fragment()
        except Exception:
            pass
        context = None
        if fragment is not None:
            try:
                context = fragment.getParentActivity()
            except Exception:
                context = None
        if AlertDialogBuilder is None or context is None:
            self._remove_hidden(user_id, reload=True)
            return
        try:
            builder = AlertDialogBuilder(context)
            builder.set_title("Убрать из Ghost List?")
            builder.set_message(
                "%s снова появится в списке чатов, уведомлениях и звонках."
                % name
            )
            builder.set_positive_button(
                "Убрать",
                lambda _builder, _which: self._remove_hidden(user_id, reload=True),
            )
            builder.set_negative_button("Отмена", None)
            builder.make_button_red(AlertDialogBuilder.BUTTON_POSITIVE)
            builder.show()
        except Exception:
            self.log("confirm dialog error: %s" % traceback.format_exc())
            self._remove_hidden(user_id, reload=True)

    def _add_page(self):
        return [
            Header(text="Добавить пользователя"),
            Input(
                key="add_query",
                text="ID или @username",
                default=str(self.get_setting("add_query", "") or ""),
                subtext="Например: 123456789 или @durov",
                icon="msg_add",
            ),
            Text(
                text="Добавить в Ghost List",
                accent=True,
                icon="msg_done",
                on_click=self._add_from_input,
            ),
            Divider(),
            Text(
                text="Быстрее всего — открыть профиль пользователя и выбрать "
                "«Ghost List: скрыть / показать».",
                subtext="Плагин работает только на этом устройстве.",
                icon="msg_info",
            ),
        ]

    def _add_from_input(self, _view=None):
        query = str(self.get_setting("add_query", "") or "").strip()
        if not query:
            self._bulletin("Введите ID или @username", "error")
            return
        if query.lstrip("-").isdigit():
            user_id = _safe_int(query)
            if user_id <= 0:
                self._bulletin("ID должен быть положительным", "error")
                return
            name = self._lookup_name(user_id)
            self.set_setting("add_query", "")
            if self._add_hidden(user_id, name, reload=True):
                self._bulletin("%s скрыт" % name, "success")
            return
        username = query[1:] if query.startswith("@") else query
        if not username:
            self._bulletin("Введите @username", "error")
            return
        self._resolve_username(username)

    def _resolve_username(self, username):
        try:
            request = TLRPC.TL_contacts_resolveUsername()
            request.username = username
        except Exception:
            self._bulletin("Не удалось создать запрос", "error")
            return

        def callback(response, error):
            if error is not None or response is None:
                self._bulletin("Не удалось найти @%s" % username, "error")
                return
            try:
                user_id = _peer_user_id(getattr(response, "peer", None))
                if not user_id:
                    self._bulletin("Это не пользователь", "error")
                    return
                name = None
                users = getattr(response, "users", None)
                if users is not None:
                    for index in range(users.size()):
                        user = users.get(index)
                        if _safe_int(getattr(user, "id", 0)) == user_id:
                            first = str(getattr(user, "first_name", "") or "").strip()
                            last = str(getattr(user, "last_name", "") or "").strip()
                            full = " ".join(part for part in (first, last) if part).strip()
                            uname = str(getattr(user, "username", "") or "").strip()
                            name = full + (" (@" + uname + ")" if uname else "")
                            break
                run_on_ui_thread(
                    lambda: self._finish_resolved(
                        user_id, name or ("@" + username)
                    )
                )
            except Exception:
                self.log("resolve callback error: %s" % traceback.format_exc())

        try:
            send_request(request, callback)
        except Exception:
            self._bulletin("Не удалось отправить запрос", "error")

    def _finish_resolved(self, user_id, name):
        self.set_setting("add_query", "")
        if self._add_hidden(user_id, name, reload=True):
            self._bulletin("%s скрыт" % name, "success")

    def create_settings(self) -> List[Any]:
        hidden = dict(self._hidden)
        items = [
            Header(text="Ghost List"),
            Text(
                text="Скрытые пользователи не появляются в списке чатов.",
                subtext="Их сообщения, уведомления, звонки, печатание и "
                "прочтения не доходят до этого устройства.",
                icon="msg_info",
            ),
            Switch(
                key="enabled",
                text="Включить Ghost List",
                default=True,
                subtext="Выключение сразу возвращает всех в список чатов",
                on_change=self._on_enabled_change,
            ),
            Switch(
                key="suppress_calls",
                text="Блокировать входящие звонки",
                default=True,
                subtext="Звонящий не узнает, что вы его не слышите",
                on_change=self._on_calls_change,
            ),
            Divider(text="Скрытые пользователи"),
        ]
        if not hidden:
            items.append(
                Text(
                    text="Список пуст",
                    subtext="Добавьте пользователя из профиля, меню чата или ниже",
                    icon="msg_info",
                )
            )
        else:
            for user_id in sorted(hidden.keys(), key=lambda uid: hidden[uid].lower()):
                name = hidden[user_id]
                items.append(
                    Text(
                        text=name,
                        subtext="ID %d · нажмите, чтобы убрать" % user_id,
                        icon="msg_delete",
                        on_click=lambda _view, uid=user_id, uname=name: self._confirm_remove(
                            uid, uname
                        ),
                    )
                )
        items.extend(
            [
                Divider(),
                Text(
                    text="Добавить пользователя",
                    subtext="По ID или @username",
                    icon="msg_add",
                    create_sub_fragment=self._add_page,
                ),
                Divider(),
                Text(
                    text="Как это работает",
                    subtext="Фильтр работает только в этом клиенте. Сервер "
                    "Telegram по-прежнему доставляет сообщения в аккаунт, "
                    "поэтому на других устройствах они будут видны.",
                    icon="msg_info",
                ),
            ]
        )
        return items
