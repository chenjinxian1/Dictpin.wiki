[[中文|常见问题与排错]] | **English**

# Troubleshooting

## Startup and environment

| Problem | What to do |
| --- | --- |
| Missing runtime or model | Run `npm run doctor` and compare with the layout and versions in [[Installation and Build|Installation-and-Build]]; build the recognizer with `.\native\build-local03.cmd` if missing |
| "Recognition component missing" | As above; make sure `native/local-asr-worker-local03.exe` is built |
| Do I need `npm install`? | No, root scripts use only Node built-ins |
| Is there an installer? | Not yet, see the [[Roadmap]] |

## Recording and recognition

| Problem | What to do |
| --- | --- |
| "No sound was received" | In Settings choose, by name, the microphone Windows Voice Recorder actually uses and **save**; check Windows microphone permission and mute |
| "Sound was recorded but no recognizable speech was found" | Move closer, speak louder and retry; check the device |
| "Speech was detected but local recognition returned no text" | Retry the segment or record again |
| Changed the microphone but nothing changed | Unsaved choices don't apply; click **Save changes** |
| A word cut in the middle of a long sentence | Over 20 seconds without a pause forces a segment boundary; fix it by hand |
| Names keep coming out wrong | Add them to the [[Personal Dictionary|Personal-Dictionary]] |

## Text cleanup

| Problem | What to do |
| --- | --- |
| No model service | Turn text cleanup off; recognition and the dictionary still work |
| "Cleanup unfinished; using local text" | The service failed, timed out or the result failed the guard; local text is kept and you can retry manually |
| Fillers still there after cleanup | Make sure **Cleanup level** is Fluent; Light only adds punctuation |
| Connection test returns 400 | Some compatible services reject streaming parameters; use an official preset or another service |
| 401 / 403 / 404 / 429 | See "Common errors" in [[Model Service Setup|Model-Service-Setup]] |

## Shortcuts and paste

| Problem | What to do |
| --- | --- |
| Shortcut does nothing | It may be taken by another app; choose another combination in Settings, or start from the tray |
| Auto-paste doesn't work | Start with the shortcut; make sure the paste helper is built and enabled; the target cannot be a password field, terminal or elevated window |
| "Check original field" | The paste outcome is uncertain; check the field before pasting manually. Dictpin never retries automatically |

## Interface

| Problem | What to do |
| --- | --- |
| Chinese on an English system / want another language | See [[Interface Language|Interface-Language]]; restart after changing |
| Save failed | Your draft is kept; copy important text first, then check disk space and write permission |

## Network and certificates

Check the official address, system clock, certificate chain and firewall. **Never disable certificate verification**, and never post keys, real dictation text or raw device logs in an issue.
