[[中文|快速上手]] | **English**

# Quick Start

Prerequisite: the environment from [[Installation and Build|Installation-and-Build]] is ready and `npm run dev` is running.

## Your first dictation (no API needed)

1. Open **Settings**, choose under **Microphone** the device Windows Voice Recorder actually uses, and click **Save changes**.
   - An unsaved microphone choice does not take effect; the system default may not be the device you use.
2. Without a model service, keep **Text cleanup** off.
3. Go back to **Results**, click **Start dictation**, speak, then click **Stop dictation**.
4. Edit the text if needed, then click **Copy** (or press `Ctrl+Enter` to copy everything).

While recording, a small voice strip at the bottom of the screen shows elapsed time and status; you can stop, cancel or copy from it.

## Set a shortcut

In **Settings → Dictation shortcut**, click the field, press a combination (for example `Ctrl+Shift+Space`) and save. Then:

- press once to start recording and again to stop;
- to discard a recording, click **Cancel** on the left of the voice strip (recoverable for 30 seconds, see [[Long Dictation and Recovery|Long-Dictation-and-Recovery]]);
- to paste straight back into the original field, start with the shortcut and turn on [[Guarded Auto-Paste|Guarded-Auto-Paste]].

The optional "copy latest result" shortcut is under **Other options** and unset by default.

## The three pages

| Page | Purpose |
| --- | --- |
| **Results** | The latest dictation: edit, copy, append more. "Versions & details" holds the original transcript, dictionary corrections and request usage |
| **Dictionary** | Manage the [[Personal Dictionary|Personal-Dictionary]] |
| **Settings** | Microphone, shortcuts, text cleanup, cleanup level, interface language, auto-paste, model connection |

The tray icon menu opens the latest result, starts/stops dictation, opens the dictionary and settings, and quits.

## Next

- Smoother text: [[Model Service Setup|Model-Service-Setup]] → [[Text Cleanup|Text-Cleanup]]
- Long or multi-part dictation: [[Long Dictation and Recovery|Long-Dictation-and-Recovery]]
- Names keep coming out wrong: [[Personal Dictionary|Personal-Dictionary]]
