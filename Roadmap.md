[[中文|路线图]] | **English**

# Roadmap

> These are **plans**, not existing features. Order and scope may change; what has shipped is recorded in [CHANGELOG.md](https://github.com/chenjinxian1/Dictpin/blob/main/CHANGELOG.md).

Dictpin's goal: **a dictation experience close to Typeless, while staying lightweight**.

## Done (0.2.2-dev.32)

- Fluent cleanup level: removes fillers and repeats, keeps only the final wording after a self-correction, lays out spoken lists, with a "delete, never invent" guard.
- Streaming cleanup requests that give up after 4 seconds without a response.
- One-time offer to enable guarded auto-paste after a dictation; the voice strip closes itself after a successful paste.
- Interface language follows Windows; English mode covers main-process messages.
- C# port of the fluent guard (`native/CleanupPolicy.cs`) in preparation for the lightweight rewrite.

## Next: lightweight

Today the app is an Electron shell plus two C# child processes. The plan is to merge them into one **.NET Framework 4.8 + WPF tray app**: the runtime ships with Windows 10/11, so users install nothing extra.

| Step | Content |
| --- | --- |
| Shared contract | Express the state machine, result and settings schemas and the cleanup fixtures as JSON that both old and new versions must pass |
| Core logic | Port the state machine, segmentation, dictionary, both cleanup guards and streaming requests to C# |
| System | Microphone (WASAPI), global shortcuts, a voice strip that doesn't steal focus |
| Storage | Keys move to DPAPI; re-enter keys once, settings and dictionary migrate automatically |
| UI | Voice strip first, then the settings / dictionary / results window |
| Memory | Load the model on demand and unload it when idle |

Targets: under 10 MB for the program itself (excluding the 239 MB model), under 60 MB idle memory, cold start under 1 second. Until the rewrite lands, the Electron version only gets fixes, no new UI.

## Later

- **Installer**: a ~10 MB setup that downloads the model on first run and checks its SHA256; an offline package that includes the model; code signing and update checks.
- **Experience**: per-app tone (experimental, off by default); one click to add an edited word to the dictionary.
- **Data control**: retention and deletion controls for the latest result.
- **Acceptance**: more real-world testing across microphones, input fields and Windows DPI settings.

Translation, Q&A, expansion and a large history dashboard remain out of scope.
