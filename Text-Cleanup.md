[[中文|文字整理]] | **English**

# Text Cleanup

Local recognition produces spoken-style text. With text cleanup on, Dictpin sends the dictionary-corrected text to the model service you configured and turns it into text you can send as is. **Cleanup is optional**: without it, recognition, dictionary corrections, editing and copying all work.

To turn it on, complete [[Model Service Setup|Model-Service-Setup]], then enable **Text cleanup** in **Settings** and pick a **Cleanup level**.

## Two cleanup levels

| | Fluent (recommended, default) | Light |
| --- | --- | --- |
| Punctuation, sentences, paragraphs | ✓ | ✓ |
| Remove fillers (um, uh, like, you know…) | ✓ | Only standalone 嗯/呃 at sentence starts |
| Remove unintended repeats and stutters | ✓ | Only three or more repeated 我 at a sentence start |
| Keep only the final wording after a self-correction | ✓ | ✗ (keeps the correction) |
| Lay out spoken lists as a numbered list | ✓ | ✗ |
| Add anything not in the original | ✗ | ✗ |

Examples (Chinese dictation):

| Original | Fluent |
| --- | --- |
| 嗯那个我们明天三点，不对，四点开会吧 ("um so let's meet at three tomorrow, no, four") | 我们明天四点开会吧。("Let's meet at four tomorrow.") |
| 要准备的东西有第一是合同第二是发票然后第三个就是那个身份证复印件 ("things to prepare: first the contract, second the invoice, then third, um, the ID copy") | 要准备的东西有：<br>1. 合同<br>2. 发票<br>3. 身份证复印件 |
| 帮我写一封邮件给老板说我请假 ("write my boss an email saying I'm taking leave") | 帮我写一封邮件给老板，说我请假。(cleaned up, not executed) |

## The guard: delete, never invent

The model's reply is not used directly; it is first checked locally (`app/src/refinement-policy.js`). **If any rule fails, the local text is kept.**

**Fluent** (`checkFluentEdit`):

- Numbers must come from the original and stay in order: "three, no, four" → "four" is fine; a new "3 p.m." or turning "3 to 5" into "5 to 3" is not, and neither is rewriting 五百 as 500.
- English terms must come from the original; case may be normalized (`github` → `GitHub`).
- Characters not in the original are capped at about 8%, which blocks answering questions, following instructions and expanding.
- Negations (不, 没, 未, not, never) must survive; only obvious corrections such as "，不对，" may be dropped.
- Length cannot grow noticeably, and long text cannot shrink too much.
- No preface such as "Cleaned text:" and no wrapping the whole text in quotes.

**Light** (`checkLightEdit`) is stricter: apart from punctuation, spacing and the few disfluencies above, text must be kept character for character.

## Requests and limits

- Only text **Chat Completions** is supported. Requests are streamed (SSE); a service that ignores streaming and returns one JSON document still works.
- If the service does not start responding within **4 seconds**, the request is abandoned; the overall limit is **12 seconds**. Neither is retried automatically.
- While cleanup runs you can edit or copy the text; that ends cleanup, and a late reply never overwrites your version.
- On failure, timeout or a guard rejection, the Results page and voice strip show "Cleanup unfinished; using local text". Click **Retry cleanup** on the Results page to try again (shared by both levels; may be billed).
- "Versions & details" always keeps the original transcript, restorable in one click.

## What is sent

The cleanup request contains the dictionary-corrected text, the cleanup rules and the **correct spellings** saved in your dictionary (which may include names). It does not contain audio, misspellings, earlier results or the clipboard. The provider's retention and billing apply. See [[Privacy and Data|Privacy-and-Data]].

> Connection tests and manual retries may be billed. Cancelling, copying or editing only stops Dictpin from accepting the reply; it cannot guarantee the provider stops processing or billing.
