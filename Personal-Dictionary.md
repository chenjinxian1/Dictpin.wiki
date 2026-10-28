[[中文|个人词典]] | **English**

# Personal Dictionary

When the recognizer doesn't know the names, products and terms you use, the personal dictionary corrects them **locally**. Corrections need no model service, and Dictpin never learns automatically or guesses homophones.

## Add a term

On the **Dictionary** page click **Add a term**:

- **Correct term**: the spelling you want, for example `Dictpin` or `Alex Morgan` (fictional).
- **Common misspellings** (optional): spellings the recognizer often produces, one per line, for example `dict pin`. Up to 12 per term.

A correct term alone is still useful: with [[Text Cleanup|Text-Cleanup]] on, correct spellings are sent to the model as reference, and English terms are normalized to the dictionary's casing (for example `github` → `GitHub`).

## Correction rules

- Single local pass; at any position the **longest** matching rule wins.
- Rules cannot involve numbers, amounts, dates or negations, so meaning never changes.
- Chinese rules need at least two characters; single-character replacements are not allowed.
- A misspelling cannot equal the correct term, and one misspelling cannot point to two different terms.
- Up to 500 terms.

## Review and undo

- **Versions & details → Dictionary corrections** on the Results page lists what was replaced.
- You can switch back to the recognition original; the current draft can be restored again.
- Deleting a term shows an undo prompt; deleted terms are archived and can be restored.

## Storage

The dictionary is stored in plaintext as `dictionary.json` in the profile folder, with deletions in `dictionary-archive.json`. See [[Privacy and Data|Privacy-and-Data]].
