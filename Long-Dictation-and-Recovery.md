[[中文|长听写、追加与恢复]] | **English**

# Long Dictation, Append and Recovery

## Long dictation: recognized as you speak

While recording, audio is split at pauses into segments (at most **20 seconds** each). One local recognizer processes them in order, and text appears segment by segment on the Results page.

- There is no 60-second limit; a session is capped at **30 minutes** or **100,000 characters**.
- If recognition falls behind, recording stops early; accepted audio is never silently trimmed.
- While recording and recognizing, the preview is read-only; edit and copy once the remaining segments finish.
- Speaking continuously without pauses may cut a word at a 20-second boundary; fix it by hand on the Results page.

## Append more

Click **Append more** on the Results page to record another part; the new text follows the previous draft:

- the previous draft, including your edits, stays unchanged and is not cleaned up again;
- [[Text Cleanup|Text-Cleanup]] processes only the new part;
- [[Guarded Auto-Paste|Guarded-Auto-Paste]] pastes only the new part, so an existing document is not pasted twice;
- **Copy** copies the combined text.

You can also tick "Append to the latest result with the shortcut" under **Settings → Other options**.

## Recover unfinished segments

Recognized text is saved immediately. Only audio that has **not yet been recognized** is kept in memory and can be recovered:

| Situation | Recoverable for |
| --- | --- |
| You clicked Cancel | 30 seconds |
| Recognition failed | Up to 5 minutes |

The Results page and voice strip show the time left; click **Recover this segment** / **Recover**.

- Recovery needs your click and never runs automatically;
- recovered text is **not** cleaned up and **not** auto-pasted;
- on expiry, Clear or quitting, the temporary audio is discarded immediately;
- this is not a full recording archive; recovery cannot be guaranteed after a crash or power loss.

Dictpin currently does not save recordings to files. See [[Privacy and Data|Privacy-and-Data]].
