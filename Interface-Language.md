[[中文|界面语言]] | **English**

# Interface Language

Dictpin's interface comes in **Simplified Chinese** and **English**.

## Default: follow the system

At startup Dictpin reads the Windows display language:

- Chinese (Simplified or Traditional) → Chinese interface;
- any other language (English, Japanese, Malay…) → English interface.

## Change it

**Settings → Interface language**: Follow system / 简体中文 / English. Takes effect **after restarting Dictpin**.

A development instance can force a language with a launch flag, which overrides the setting:

```powershell
npm run dev -- --ui-language=en
npm run dev -- --ui-language=zh-CN
```

Priority: launch flag > setting > Windows display language.

## What it doesn't change

The interface language only changes presentation. It does not translate your dictated text, dictionary terms or microphone names, and does not change the recognition language. By convention the "简体中文" option is shown in Chinese in the English interface too.

SenseVoice supports Mandarin, Cantonese, English, Japanese and Korean; only Mandarin and English have been evaluated. The README exists in six languages; that does not mean six interface or recognition languages.

## Still see Chinese in the English interface?

Open an issue with a screenshot (without personal text or keys). The maintainer's check scans every Chinese string for an English counterpart, and new gaps are added to `app/renderer/dictation-i18n-messages.js`.
