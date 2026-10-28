[[中文|安装与构建]] | **English**

# Installation and Build

Dictpin is currently a **Windows x64 source-code development build** with no verified installer. Runtimes and models are not included in the repository. The full reference is [docs/INSTALL.md](https://github.com/chenjinxian1/Dictpin/blob/main/docs/INSTALL.md).

## 1. Prepare the environment

| Component | Version / file | Source |
| --- | --- | --- |
| Node.js | 24 or later, x64, with `node` and `npm` on PATH | [nodejs.org](https://nodejs.org/en/download) |
| Electron | **44.8.0** full distribution `electron-v44.8.0-win32-x64.zip` (copying only `electron.exe` is not enough) | [Electron Releases](https://github.com/electron/electron/releases/tag/v44.8.0) |
| sherpa-onnx | **1.13.8** `sherpa-onnx-v1.13.8-win-x64-shared-MD-Release-no-tts.tar.bz2`, keeping the whole `bin` DLL set | [sherpa-onnx 1.13.8](https://github.com/k2-fsa/sherpa-onnx/releases/tag/v1.13.8) |
| SenseVoice model | `sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17`: `model.int8.onnx` + `tokens.txt` | [Official instructions](https://k2-fsa.github.io/sherpa/onnx/sense-voice/pretrained.html) |
| Silero VAD | `silero_vad.onnx` | [sherpa release asset](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/silero_vad.onnx) |
| C# compiler | Built into Windows: `%SystemRoot%\Microsoft.NET\Framework64\v4.0.30319\csc.exe` | Nothing to download |

> sherpa-onnx runtimes are not interchangeable across versions; the recognizer checks for `1.13.8`. Model weights have their own licenses; read [THIRD_PARTY_NOTICES.md](https://github.com/chenjinxian1/Dictpin/blob/main/THIRD_PARTY_NOTICES.md) before redistributing.

## 2. Directory layout

```text
parent/
  Dictpin/                              ← this repository
    app/
    native/local-asr-worker-local03.exe  ← built locally, ignored by Git
    scripts/
  runtime/                              ← full Electron distribution
    electron.exe
    version                             ← contains 44.8.0
  local-asr-evaluation/
    runtime/bin/                        ← full sherpa-onnx DLL set
      sherpa-onnx-c-api.dll
    models/sensevoice/
      model.int8.onnx
      tokens.txt
    models/silero_vad.onnx
    licenses/                           ← keep the supplied notices
```

The recognizer finds resources relative to its own location; there is no model-directory setting. If Electron lives elsewhere, point to it in the ignored `.local/dependencies.json`:

```json
{"electron":"C:\\path\\to\\electron\\electron.exe"}
```

## 3. Build the native helpers

```powershell
git clone https://github.com/chenjinxian1/Dictpin.git
cd Dictpin
.\native\build-local03.cmd     # recognizer: native/local-asr-worker-local03.exe
.\native\build-delivery.cmd    # optional guarded-paste helper: native/dictpin-delivery.exe
```

Both executables stay local and are ignored by Git. Without the paste helper, recognition and copying still work; only auto-paste is unavailable.

## 4. Check before launching

```powershell
npm run doctor                    # runtime and model layout
npm run check                     # syntax, file completeness and docs
node scripts/package-inputs.cjs   # packaging inputs (reports distributionReady:false, which is expected)
npm run check:docs                # doc links and six-language navigation
```

None of these open the microphone or load a model. Root scripts use only Node built-ins, so **no `npm install` is needed**.

## 5. Launch

```powershell
npm run dev
```

The development instance uses its own profile under `work/dev/profile/` and does not start recording by itself. On first launch, text cleanup and global shortcuts are off.

To force the interface language (see [[Interface Language|Interface-Language]]):

```powershell
npm run dev -- --ui-language=en
npm run dev -- --ui-language=zh-CN
```

Next: [[Quick Start|Quick-Start]].

## Build status

There is **no working installer build command** yet. The existing electron-builder metadata cannot package the recognizer, DLLs and models into a standalone program; signed installs, updates and uninstall are not implemented. See the [[Roadmap]].
