from datetime import datetime

from base_plugin import BasePlugin
from client_utils import get_messages_controller, run_on_queue
from android_utils import run_on_ui_thread
from java import jlong
from ui.settings import Divider, EditText, Header, Switch, Text

__id__ = "cipralex"
__name__ = "Cipralex"
__description__ = "Schedule selected chats to enter and leave the archive."
__author__ = "Cipralex contributors"
__version__ = "0.1.1"
__icon__ = "exteraPlugins/1"
__app_version__ = ">=13.1.1"
__sdk_version__ = ">=1.4.6.4"


class CipralexPlugin(BasePlugin):
    CHECK_INTERVAL_MS = 60_000

    def on_plugin_load(self):
        self._scheduled_task = None
        self._schedule_tick()

    def on_plugin_unload(self):
        task = getattr(self, "_scheduled_task", None)
        if task is not None:
            try:
                task.cancel()
            except Exception:
                pass
            self._scheduled_task = None

    def _schedule_tick(self):
        self._scheduled_task = run_on_queue(self._tick, delay=self.CHECK_INTERVAL_MS)

    @staticmethod
    def _parse_ids(raw):
        result = []
        for part in str(raw or "").replace("\n", ",").split(","):
            try:
                value = int(part.strip())
                if value != 0 and value not in result:
                    result.append(value)
            except (TypeError, ValueError):
                continue
        return result

    @staticmethod
    def _parse_time(value, fallback):
        try:
            hour_text, minute_text = str(value).strip().split(":")
            hour, minute = int(hour_text), int(minute_text)
            if 0 <= hour <= 23 and 0 <= minute <= 59:
                return hour * 60 + minute
        except Exception:
            pass
        return fallback

    @staticmethod
    def _inside_window(now, start, end):
        if start == end:
            return False
        if start < end:
            return start <= now < end
        return now >= start or now < end

    def _tick(self):
        try:
            if not self.get_setting("enabled", False):
                return

            now = datetime.now()
            minute = now.hour * 60 + now.minute
            start = self._parse_time(self.get_setting("start_time", "22:00"), 22 * 60)
            end = self._parse_time(self.get_setting("end_time", "07:00"), 7 * 60)
            active = self._inside_window(minute, start, end)

            selected = self._parse_ids(self.get_setting("chat_ids", ""))
            owned = self._parse_ids(self.get_setting("owned_chat_ids", ""))
            controller = get_messages_controller()

            if active:
                for dialog_id in selected:
                    dialog = controller.dialogs_dict.get(jlong(dialog_id))
                    if dialog is None or dialog_id in owned:
                        continue
                    # Only archive chats that are currently in the main folder.
                    if int(dialog.folder_id) == 0:
                        self._move_chat(controller, dialog_id, 1)
                        owned.append(dialog_id)
                self.set_setting("owned_chat_ids", ",".join(str(x) for x in owned))
            else:
                # Restore only chats Cipralex previously moved and which remain
                # in the archive. If a user moved one elsewhere, leave it alone.
                for dialog_id in owned:
                    dialog = controller.dialogs_dict.get(jlong(dialog_id))
                    if dialog is not None and int(dialog.folder_id) == 1:
                        self._move_chat(controller, dialog_id, 0)
                self.set_setting("owned_chat_ids", "")
        except Exception as error:
            self.log(f"Scheduler check failed: {error}")
        finally:
            self._schedule_tick()

    def _move_chat(self, controller, dialog_id, folder_id):
        def action():
            try:
                controller.addDialogToFolder(jlong(dialog_id), int(folder_id), 0, 0)
            except Exception as error:
                self.log(f"Could not move chat {dialog_id}: {error}")
        run_on_ui_thread(action)

    def _on_enabled_changed(self, value):
        # Keep ownership records when paused. If the plugin is re-enabled after
        # the configured window, it can safely restore only its own archived chats.
        self.set_setting("enabled", bool(value))

    def create_settings(self):
        return [
            Header(text="Расписание архива"),
            Switch(
                key="enabled",
                text="Включить расписание",
                default=False,
                subtext="Проверка выполняется, пока AyuGram запущен.",
                on_change=self._on_enabled_changed,
            ),
            EditText(
                key="chat_ids",
                hint="ID чатов через запятую",
                default="",
                multiline=True,
                max_length=2000,
            ),
            EditText(
                key="start_time",
                hint="Начало, ЧЧ:ММ",
                default="22:00",
                max_length=5,
                mask="[0-9:]*",
            ),
            EditText(
                key="end_time",
                hint="Окончание, ЧЧ:ММ",
                default="07:00",
                max_length=5,
                mask="[0-9:]*",
            ),
            Divider(text="Как это работает"),
            Text(
                text="В активное время чаты из списка перемещаются в архив. "
                     "После окончания окна плагин возвращает только те чаты, "
                     "которые сам переместил и которые всё ещё находятся в архиве."
            ),
            Text(
                text="Ранняя сборка: пока нужно указывать числовые ID чатов. "
                     "Нативный экран выбора чатов и проверка на конкретной версии AyuGram "
                     "ещё не готовы.",
                subtext="Сначала проверь ID и расписание; не включай автоматизацию вслепую."
            ),
        ]
