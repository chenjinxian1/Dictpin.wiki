[[中文|安全自动粘贴]] | **English**

# Guarded Auto-Paste

When enabled, a dictation started with the **shortcut** is pasted back into the field you were in when you pressed it. **Off by default**; you must turn it on explicitly.

## Turn it on

1. Build the paste helper: `.\native\build-delivery.cmd` (see [[Installation and Build|Installation-and-Build]]).
2. Either:
   - after a completed dictation, the Results page offers once: **Turn on auto-paste / Don't show again**;
   - or enable **Guarded auto-paste** in **Settings** and save.
3. Put the cursor in an editable field, press the dictation shortcut, speak, press it again.

After a successful paste the voice strip shows **Pasted** and closes after one second.

## When it won't paste

Dictpin would rather not paste than paste into the wrong place:

- dictation started from the Dictpin window (not the shortcut) has no external target and always stays manual;
- the target is a password field, terminal, elevated window or unsupported control;
- focus, caret, target process or clipboard changed during recording;
- recordings stopped early for resource protection, and recovered text.

In these cases the text is kept and the voice strip offers Copy.

## Good to know

- Pasting **replaces the clipboard** with the new text; earlier clipboard content is not read or backed up.
- "Paste keys sent" does not prove the target received them; when unsure, Dictpin shows **Check original field** and **never retries automatically**, to avoid double pastes.
- While a paste is pending, new recording, append and editing are blocked.
- In append mode only the new part is pasted.

This is a development feature; compatibility with different fields, focus and clipboard behavior still need real-world acceptance. Technical details: the "Optional guarded Windows delivery" section of [docs/PRIVACY.md](https://github.com/chenjinxian1/Dictpin/blob/main/docs/PRIVACY.md).
