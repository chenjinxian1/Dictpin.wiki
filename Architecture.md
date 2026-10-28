[[中文|架构]] | **English**

# Architecture

Dictpin is an Electron 44 app with a vanilla JavaScript front end (no framework, no bundler). Recognition and pasting run in two separate C# child processes.

## Processes

```text
┌──────────────────────── Electron main process (app/src) ────────────────────────┐
│ dictation-main.js   windows, tray, shortcuts, interface language, state broadcast │
│ dictation-ipc.js    IPC handlers and validation (settings, results, dictionary…)  │
│ Controller chain: segmented-controller → dictation-controller → controller       │
│ dictation-store.js  settings, latest result, dictionary and key storage          │
└───────┬───────────────────────────┬───────────────────────────┬──────────────────┘
        │ IPC (contextBridge)        │ stdin/stdout JSON lines    │ stdin/stdout
┌───────▼──────────┐       ┌────────▼─────────────────┐ ┌───────▼─────────────────┐
│ Renderers        │       │ Recognizer               │ │ Paste helper (optional) │
│ (sandboxed)      │       │ local-asr-worker-local03 │ │ dictpin-delivery.exe    │
│ main window      │       │ SenseVoice + Silero VAD  │ │ UI Automation+clipboard │
│ voice strip      │       │                          │ │                         │
└──────────────────┘       └──────────────────────────┘ └─────────────────────────┘
```

- Renderers run with `sandbox`, `contextIsolation` and a strict CSP, and talk to the main process only through `window.dictation` from `dictation-preload.js`.
- Both C# programs are built with the .NET Framework 4 compiler `csc.exe` that ships with Windows; no extra runtime is needed.

## Data flow of one dictation

1. **Capture** (renderer): `pcm-capture.js` + `pcm-worklet.js` capture 16 kHz mono PCM16; `pcm-segmenter.js` splits at pauses (max 20 s) and sends segments via `audio:segment`.
2. **Recognition** (main → recognizer): `segment-pipeline.js` queues segments; `local-asr.js` writes them to the recognizer and reads text back in order. The recognizer releases the model after 3 idle minutes.
3. **Dictionary**: `dictionary.js` / `local-dictionary.js` apply longest-match replacements locally.
4. **Cleanup** (optional): `dictation-edit.js` builds the request, `requestChatStream` in `api.js` streams it, and `refinement-policy.js` checks the reply with `checkFluentEdit` or `checkLightEdit`; on failure the local text is kept.
5. **Delivery**: the user copies (`dictation-actions.js`), or `safe-paste.js` drives the helper for one guarded paste.
6. **Storage**: `dictation-store.js` saves the latest result; `usage-ledger.js` records usage metadata.

State is broadcast to both windows by `publish()`. Phases: `starting → recording → stopping → processing / transcribing / refining → done`, plus `error` and `cancelled`. Structured `stage` and `cleanupStatus` fields drive the UI instead of message text.

## Main modules

| Location | Module | Responsibility |
| --- | --- | --- |
| `app/src` | `dictation-main.js` | Startup, windows, tray, interface language (flag > setting > Windows display language) |
| | `dictation-ipc.js` | All IPC channels and input validation, `settingsPatch` |
| | `controller.js` / `dictation-controller.js` / `segmented-controller.js` | Session state machine, cleanup flow, segmented dictation and recovery |
| | `settings.js` | Defaults and validation (`validateSettings` also filters what is persisted) |
| | `store.js` / `dictation-store.js` / `service-profiles.js` | Persistence, provider profiles and keys |
| | `api.js` / `dictation-edit.js` / `refinement-policy.js` | Cleanup request, stream parsing, guards |
| | `local-asr.js` | Recognizer process management |
| | `safe-paste.js` / `delivery-planner.js` | Paste helper management and delivery policy |
| | `shortcut-manager.js` | Global shortcut registration, recording and restore |
| | `dictation-overlay-lifecycle.js` | Voice strip window show, dismiss and auto-close |
| | `text-service-diagnostics.js` / `provider-checks.js` | Test cleanup and model listing |
| `app/renderer` | `dictation.html` / `dictation-app.js` | Main window: results, dictionary, settings |
| | `voice-bar.*` | Bottom voice strip |
| | `dictation-ui-state.js` | Pure functions deriving the UI from a state snapshot |
| | `dictation-i18n.js` / `dictation-i18n-messages.js` | English presentation: UI string table and main-process message table |
| | `provider-*.js` | Model service form, presets, endpoint parsing, drafts |
| `native` | `LocalAsrWorker.Local03.cs` | Recognizer (sherpa-onnx C API) |
| | `WindowsDelivery.cs` | Paste helper |
| | `CleanupPolicy.cs` | C# port of `checkFluentEdit` for the future .NET host |

## How the interface language works

The UI is written in Chinese. In English mode, `dictation-i18n.js` uses a MutationObserver to replace Chinese on the page: first the UI string table, then the main-process message table, then rules for composed messages (such as HTTP status errors). Result text, the original transcript, dictionary terms and microphone names are user content and never translated.

## Security boundaries

- Renderers have no Node access; navigation, new windows and webviews are blocked.
- Microphone permission is granted only to the main window and only while recording.
- Keys stay in the main process and are never broadcast to pages.
- Model requests don't follow redirects, responses are size-capped, and provider error bodies are not passed through.
