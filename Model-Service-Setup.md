[[中文|模型服务配置]] | **English**

# Model Service Setup

[[Text Cleanup|Text-Cleanup]] needs a text model service compatible with **Chat Completions**. Recognition, the dictionary, editing and copying do **not** need one. Full reference: [docs/API_CONFIGURATION.md](https://github.com/chenjinxian1/Dictpin/blob/main/docs/API_CONFIGURATION.md).

![API settings (English mode, empty key)](https://raw.githubusercontent.com/chenjinxian1/Dictpin/main/docs/images/settings.png)

## Choose a provider

Open **Settings → Model connection** and pick a **Provider**:

| Provider | Preset | You fill in |
| --- | --- | --- |
| Qwen (Alibaba Model Studio) | Region-specific workspace address; suggests `qwen-flash`, or `qwen-plus` | Region, workspace ID, matching key |
| DeepSeek | Full endpoint `https://api.deepseek.com/chat/completions`; `deepseek-flash` | Key |
| OpenAI | `https://api.openai.com/v1`; `gpt-6-luna` | Key |
| SiliconFlow | `https://api.siliconflow.cn/v1`; suggestions only, no model preselected | Model and key |
| Local compatible service | Loopback-address guidance only | Actual address and model ID; key optional for anonymous servers |
| Custom | Chat Completions guidance | HTTPS address, model and key |

Qwen regions: Beijing, Singapore, Hong Kong, Tokyo, Frankfurt, Virginia. Presets were checked against official docs on 2026-10-28, not against real accounts.

## Drafts and saving

- Each provider/region remembers its own settings and key; only one is active at a time.
- Switching providers or typing only changes the draft and **sends no request**; the UI distinguishes "Active" from "Active after saving".
- **Save changes** commits; if saving fails the previous settings stay active. No restart needed.
- A running dictation keeps the settings it started with.

Address rules: HTTPS required (HTTP allowed for loopback); no username/password, query or `#` fragment; redirects are not followed. Base URLs get `/chat/completions` appended; full endpoints are used as is. The UI shows the final request URL.

## Keys

- Blank = keep this profile's existing key; another provider's key is never borrowed.
- **Remove key** applies on save and can be undone before saving.
- New keys are session-only by default; tick **Save with system secure storage** to encrypt them to disk (Electron `safeStorage`, tied to your Windows account). If encryption fails, the whole save fails; there is no plaintext fallback.
- Changing the address or region requires replacing or removing the old key.
- Keys stay in the main process and are never returned to the page as plaintext or hashes.

## Test and fetch models

- **Test cleanup**: sends a fixed fictional Chinese/English sample through exactly the same request and checks as real cleanup, within 12 seconds. Passing proves only that this sample works. **May be billed.**
- **Built-in model suggestions**: offline, no key needed; picking one fills the model name.
- **Fetch models online**: queries the current service's model list, capped at 10 seconds, 500 models and 2 MiB. No request is sent to a remote service without a key. A listed model is not necessarily suitable for cleanup.

Changing the address, region, model or key invalidates an earlier test result. Testing, fetching and saving cannot run at the same time.

## Common errors

| Symptom | What to do |
| --- | --- |
| 401 / 403 | Check this profile's key, permissions and matching region/workspace |
| 404 | Check the model ID and final request URL |
| 400 / 422, incompatible reply | Check that the API and model support Chat Completions; some compatible services reject streaming parameters |
| 429, 5xx | Check quota and service status; local text is kept, retry manually if needed |
| Timeout / cancel | Local text is kept; the provider may still process and bill |
| No usable key | This dictation continues with local text; configure later |

Never paste real keys into issues or screenshots.
