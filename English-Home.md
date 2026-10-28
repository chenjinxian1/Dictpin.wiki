[[中文|Home]] | **English**

# Dictpin Wiki

**Dictpin is a compact Windows dictation tool: speak, review, then copy or auto-paste, and get back to work.**

Speech is recognized on your computer with SenseVoice, a personal dictionary fixes names and terms locally, and optional text cleanup runs through a model service you configure.

![Dictpin main window (English mode, demo data)](https://raw.githubusercontent.com/chenjinxian1/Dictpin/main/docs/images/results.png)

> **Status: source-code development build (`0.2.2-dev.32`).** There is no verified installer yet; prepare the runtime and models as described in [[Installation and Build|Installation-and-Build]]. Dictpin has no official affiliation with Typeless.

## What it does

| Capability | Details |
| --- | --- |
| Local recognition | SenseVoice int8 + Silero VAD on the CPU; never falls back to cloud recognition on its own |
| Personal dictionary | Save correct spellings and common misspellings; replaced locally, reviewable and undoable |
| Text cleanup (optional) | **Fluent**: removes fillers and repeats, keeps only the final wording after a self-correction, lays out spoken lists. **Light**: punctuation and sentence breaks only |
| Long dictation and append | Recognized segment by segment at pauses, up to 30 minutes per session; add more after the previous draft |
| Recovery | Unfinished segments can be recovered for 30 seconds after Cancel or 5 minutes after a failure |
| Guarded auto-paste (optional) | Pastes into the original field after shortcut dictation; off by default and needs your explicit consent |
| Interface language | Follows the Windows display language (Chinese systems show Chinese, all others English); changeable in Settings |

Out of scope: translation, question answering, text expansion and a large history dashboard.

## Start here

- **First time**: [[Installation and Build|Installation-and-Build]] → [[Quick Start|Quick-Start]]
- **Smoother text**: [[Model Service Setup|Model-Service-Setup]] → [[Text Cleanup|Text-Cleanup]]
- **Text straight into the field**: [[Guarded Auto-Paste|Guarded-Auto-Paste]]
- **Something wrong**: [[Troubleshooting]]
- **Where data goes**: [[Privacy and Data|Privacy-and-Data]]
- **Contributing**: [[Architecture]] → [[Development and Contributing|Development-and-Contributing]]

## Workflow

```text
Start dictation → selected microphone → local segmented recognition
               → personal dictionary → (optional) text cleanup
               → review / edit → copy, or guarded auto-paste
```

## Links

- Source: [chenjinxian1/Dictpin](https://github.com/chenjinxian1/Dictpin)
- Changelog: [CHANGELOG.md](https://github.com/chenjinxian1/Dictpin/blob/main/CHANGELOG.md)
- License: original project code and assets are [MIT](https://github.com/chenjinxian1/Dictpin/blob/main/LICENSE); third-party components are listed in [THIRD_PARTY_NOTICES.md](https://github.com/chenjinxian1/Dictpin/blob/main/THIRD_PARTY_NOTICES.md)
