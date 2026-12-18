# Cipralex Parental Control

Android companion project for user-visible, schedule-based chat organization in AyuGram.

## Current technical finding

AyuGram for Android is a fork of exteraGram. Its public feature documentation describes features such as Ghost Mode, message history, and message filters, but does not document a public plugin API or a supported external API for archiving/restoring individual chats.

References:
- https://docs.ayugram.one/android/
- https://github.com/AyuGram/AyuGram4A

## Product goal

Let an authorized user choose specific chats and define weekly time windows during which those chats should be archived, then restore only chats that this tool itself archived when the window ends.

## Safety and privacy requirements

- No reading, exporting, or collecting message contents.
- No stealth operation, hidden monitoring, or bypassing Android permission prompts.
- Show a clear status when scheduling is active.
- Keep a local record of which chats the tool itself archived so it never restores unrelated archived chats.
- Provide an obvious pause/disable control.

## Integration status

**Not implemented yet.** The public AyuGram materials reviewed so far do not establish a supported plugin interface for archive actions. Do not claim that a companion app can archive chats until a documented, supported integration is identified.

## Next engineering steps

1. Confirm whether the installed AyuGram build exposes a documented plugin/extension mechanism or supported intent/API for chat archive actions.
2. If a supported interface exists, build a small adapter around it.
3. Implement local schedule storage and a transparent scheduler.
4. Test archive/restore behavior without touching chats outside the user's selected list.

If no supported interface exists, keep the scheduler as a standalone planning/reminder tool rather than using hidden UI automation or accessing private message data.
