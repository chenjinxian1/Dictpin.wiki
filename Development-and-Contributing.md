[[中文|开发与贡献]] | **English**

# Development and Contributing

Read [AGENTS.md](https://github.com/chenjinxian1/Dictpin/blob/main/AGENTS.md), [CONTRIBUTING.md](https://github.com/chenjinxian1/Dictpin/blob/main/CONTRIBUTING.md) and [SECURITY.md](https://github.com/chenjinxian1/Dictpin/blob/main/SECURITY.md) in the repository first.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start a development instance (own profile, no automatic recording) |
| `npm run dev -- --ui-language=en` | Start with the English interface |
| `npm run doctor` | Check external runtimes and models |
| `npm run check` | Syntax, production file list, packaging inputs and docs |
| `npm run check:docs` | Doc links, six-language navigation, screenshots |
| `node scripts/package-inputs.cjs` | Packaging input check |
| `.\native\build-local03.cmd` | Build the recognizer |
| `.\native\build-delivery.cmd` | Build the paste helper |

When adding a front-end or main-process file, add it to `build.files` in `app/package.json`, or `npm run check` reports it missing.

## Conventions

- **Scope**: local dictation, explicit dictionary rules, optional text cleanup, editing, explicit copying and consent-based guarded paste. No translation, Q&A, expansion or large history dashboard.
- **Auto-paste** must stay off by default and turn on only with explicit user consent.
- **Tests and benchmarks stay out of the public repository**: automated tests, fixtures, benchmarks and internal reviews live in a separate local maintenance workspace. `test/` and similar folders are ignored, and `npm run check` fails if a test folder is inside the repository.
- **Never in Git**: `work/`, `.local/`, profiles, recordings, models, runtimes, keys, private paths and raw logs.
- **When validating**, never read real keys, profiles, dictation text or recordings; never open the microphone automatically, make paid requests, or stop or replace a running app.
- **UI changes** need a visual check with fictional data (light/dark, small window, high contrast).
- **New UI text** is written in Chinese, with English added to `dictation-i18n.js` (UI strings) or `dictation-i18n-messages.js` (main-process messages).

## Versions and changelog

Versions look like `0.2.2-dev.N`. The convention is two commits:

1. **Feature commit**: the code change, plus a section under `## Unreleased` in `CHANGELOG.md` titled "… — local development candidate", with the change description and a Validation paragraph (checks run, what still needs manual acceptance).
2. **Version commit** `chore: version … as 0.2.2-dev.N`: update `package.json` at the root and in `app/`, the titles of all six READMEs, move the Unreleased content to `## [0.2.2-dev.N] - date`, and reset Unreleased to "No changes recorded yet."

## Reporting issues

- Include the Windows version, Dictpin version, steps to reproduce and expected result;
- use only fictional content in screenshots — no keys, real dictation text or raw logs;
- for security issues read SECURITY.md first and don't disclose details publicly.
