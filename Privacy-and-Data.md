[[中文|隐私与数据]] | **English**

# Privacy and Data

This page summarizes [docs/PRIVACY.md](https://github.com/chenjinxian1/Dictpin/blob/main/docs/PRIVACY.md), which is authoritative. It describes the current development build and is not a privacy certification.

## What stays on your computer

- Recording starts only when you explicitly start it. Audio becomes 16 kHz mono PCM and goes to the local SenseVoice recognizer. **No automatic cloud recognition.**
- Personal dictionary corrections run locally.
- **No new recording files are saved.** Only unrecognized segments stay briefly in memory (30 seconds after Cancel, up to 5 minutes after a failure) and are discarded on expiry, Clear or quitting.

## What is written to disk

The development profile is `work/dev/profile/` (ignored by Git).

| File | Contents |
| --- | --- |
| `settings.json` | Microphone, shortcuts, cleanup settings, provider profiles; optional encrypted keys. Settings themselves are not encrypted |
| `recent-result.json` | The latest result: recognition original, dictionary-corrected draft, current edit, in **plaintext**, with no automatic expiry yet |
| `dictionary.json` | Dictionary terms and correction rules, plaintext |
| `dictionary-archive.json` | Archive of deleted terms, for undo |
| `token-usage.json` | Request, model, timing and token metadata; no text bodies or keys |

"No recordings saved" does not mean "no text saved". Copy important text yourself, and copy before quitting if a save fails.

## What goes over the network (only with text cleanup on)

- The dictionary-corrected text and cleanup rules;
- the **correct spellings** saved in your dictionary (may include names);
- authentication and normal network metadata.

**Not sent**: audio, misspellings, earlier results, the clipboard. The provider decides retention, processing location and billing; check them before using sensitive material.

"Test cleanup" sends only a fixed fictional sample. "Fetch models online" sends only authentication. Choosing a provider, typing and saving never send requests on their own.

## Keys

- Keys stay in the main process and are never returned to the page.
- Session-only by default; choosing "Save with system secure storage" encrypts them to disk. If encryption fails nothing is saved; there is no plaintext fallback.
- System encryption cannot defend against malware running as the same Windows user.

## Auto-paste

See [[Guarded Auto-Paste|Guarded-Auto-Paste]]: off by default; when on it replaces the clipboard but never reads earlier clipboard content or the target field's text.

## When sharing or reporting

Do not publish `work/`, `.local/`, profiles, models or runtime files, screenshots with keys, or real dictation text. For security issues, read [SECURITY.md](https://github.com/chenjinxian1/Dictpin/blob/main/SECURITY.md) first.
