# Cipralex — AyuGram plugin

Cipralex is a Python plugin for **AyuGram Android Full** / the exteraGram plugin engine. It is not a separate app.

## Current prototype (0.1.1)

- Daily archive window with configurable start and end times.
- Explicit list of dialog IDs (comma-separated).
- Uses the host `MessagesController.addDialogToFolder()` method.
- Tracks chats it moved and restores only those still in the archive.
- Does not inspect message contents.
- Pausing the schedule preserves ownership records so the plugin can restore its own chats after it is enabled again.

## Current limitation

The first prototype accepts numeric dialog IDs. A native in-client chat picker is not implemented yet. Do not enable the schedule until the IDs and times have been checked. Test with one nonessential chat first.

## Install for testing

1. In AyuGram Full, enable the plugin engine in Preferences → Plugins.
2. Enable developer mode on the plugin information screen.
3. Copy `cipralex.py` into the app's plugin directory, then reload the plugin.
4. Open Cipralex settings, enter chat IDs and times, and leave the switch disabled until checked.

The documented exteraGram plugin directory is similar to:
`/data/user/0/com.exteragram.messenger/files/plugins/cipralex.py`

## Runtime limits

- The scheduler checks once per minute while the AyuGram process and plugin are alive.
- It is not an Android alarm and cannot promise execution while AyuGram is force-stopped, the device is off, or the plugin is unloaded.
- The archive API was confirmed in the exteraGram source tree; it still needs testing against the exact AyuGram Full build installed on the device.
- Metadata currently targets app version `>=13.1.1` and Python SDK `>=1.4.6.4`. Older builds may reject the plugin.

## Privacy and restore behavior

No message text, media, or chat history is read or exported. The plugin stores only configured dialog IDs, schedule times, and IDs it moved into the archive. It restores only its own recorded chats that remain in the archive; if a user moves a chat elsewhere, the plugin leaves it alone.

## References

- https://t.me/s/AyuGramReleases
- https://plugins.exteragram.app/docs
- https://plugins.exteragram.app/docs/setup
- https://plugins.exteragram.app/docs/plugin-settings
- https://github.com/exteraSquad/exteraGram/blob/main/TMessagesProj/src/main/java/org/telegram/messenger/MessagesController.java
