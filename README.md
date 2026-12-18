# Cipralex — AyuGram chat scheduling plugin

A Python plugin for the **AyuGram Android full build** (not a separate Android app).

## Goal

Let the user explicitly select chats and set time windows. At the start of a window, move only those selected chats into Telegram's archive; when the window ends, restore only chats that this plugin itself moved, and only if they are still in the archive.

## Confirmed compatibility

- AyuGram's official release channel states that the Android **full** APK includes plugin support; the lite APK does not.
- AyuGram Android is based on exteraGram.
- The exteraGram plugin SDK documents Python plugins, Java interop/reflection, and the MessagesController class.
- In the exteraGram Android source, MessagesController.addDialogToFolder(long dialogId, int folderId, int pinnedNum, long taskId) exists. Folder 1 is the archive and folder 0 is the main dialog list. The method performs the client-side update and sends the folder change to Telegram.

References:
- https://t.me/s/AyuGramReleases
- https://plugins.exteragram.app/docs
- https://plugins.exteragram.app/docs/common-source-classes
- https://github.com/exteraSquad/exteraGram/blob/main/TMessagesProj/src/main/java/org/telegram/messenger/MessagesController.java

## Important implementation constraints

- This repository is a plugin project, not a companion app.
- The plugin must use the installed AyuGram/exteraGram plugin SDK version and be tested against the user's exact AyuGram build.
- The archive method is present in the exteraGram source tree; its availability and behavior must still be verified against the exact AyuGram build being targeted.
- A plugin can only run scheduled work while its host process is alive unless a supported persistent scheduling mechanism is confirmed. Do not promise execution while AyuGram is force-stopped or the device is off.
- Before archiving, record which selected chats were in the main list. On restore, only restore plugin-owned chats that are still in folder 1. Never move a chat that the user has manually moved to another folder.
- Do not read, export, or collect message contents. No stealth monitoring or bypassing Android permission prompts.
- Show active schedules and provide pause/disable controls.

## Status

**Feasibility confirmed for a plugin on AyuGram full.** A complete, tested plugin package has not been implemented yet. Next steps are to pin the SDK/API version, implement the selection/settings UI and schedule persistence, then test archive/restore on the target build.
