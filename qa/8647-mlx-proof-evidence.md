# QwenPaw #8647 — manual MLX verification (2026-12-26)

Environment: Apple M5 Max, arm64, macOS 27.4, Python 3.11.16 (existing dev venv).

Isolation: a temporary QwenPaw data directory (`QWENPAW_WORKING_DIR`) and a temporary
`HOME` were used for the whole run. The bundled `local-llamacpp` plugin was copied from
the temporary merged tree into the isolated `plugins/` directory. No real `~/.qwenpaw`
data, user configuration, credentials, or chat history was read, and no cloud API key
was configured.

Runtime tree: `35e35100eaacb96e0869c8060b5a80f5f712b590` (#8647) with
`77b3ab0cc93c1180f20be5d0cf196172566ded1c` (#8648) merged cleanly
(`git merge --no-commit --no-ff`, merge-base `1810938888`) for the Console UI.
The merged tree was temporary; neither PR branch was modified. The console was rebuilt
from that tree (`npm run build`, exit 0), and the build output contains the #8648 MLX
UI strings (`localEngineMlx`, `LocalRuntimePanel`, `LocalModelManageModal`).

```text
$ git -C <merged tree> rev-parse HEAD
35e35100eaacb96e0869c8060b5a80f5f712b590
$ git -C <merged tree> merge --no-commit --no-ff 77b3ab0cc93c1180f20be5d0cf196172566ded1c
Automatic merge went well; stopped before committing as requested
$ npm run build   # in console/
Initial bundle: 0.148 MiB raw, 0.046 MiB Brotli across 3 assets.
BUILD_EXIT=0
```

## Steps and real results (all through the real plugin/app)

1. **Managed runtime install** — `POST /api/local-models/server/download?engine=mlx`
   → accepted, then completed. The runtime was created under the isolated plugin data
   directory (`.../runtime/mlx/venv`), and `pip` reported
   `Successfully installed ... mlx-lm-0.32.2 ...`. The install marker reads `0.32.2`.

2. **Model download** — `POST /api/local-models/models/download` with
   `{"model_name":"mlx-community/Qwen3-0.6B-4bit","engine":"mlx","source":"huggingface"}`
   → completed; Hugging Face transfer reported 351,388,975 bytes. The model directory
   contains `config.json` and `model.safetensors` (335 MB on disk).

3. **Server start** — `POST /api/local-models/server` with
   `{"model_id":"mlx-community/Qwen3-0.6B-4bit","engine":"mlx"}`
   → HTTP 200, `{"port":63934,"engine":"mlx",...}`. The process started by QwenPaw was:

   ```text
   <mlx venv>/bin/python -m mlx_lm server --model <model dir> \
     --host 127.0.0.1 --port 63934 --log-level INFO
   ```

   `GET /api/local-models/server?engine=mlx` then reported
   `installed=true, running=true, available=true, version="0.32.2", accelerator="metal"`.

4. **Real completion from the MLX OpenAI-compatible endpoint** —
   `GET http://127.0.0.1:63934/v1/models` → HTTP 200;
   `POST http://127.0.0.1:63934/v1/chat/completions` with the downloaded model
   → HTTP 200, `finish_reason: "stop"`, assistant content `Hello! 🌞`
   (usage: 19 prompt / 6 completion tokens). The direct request passed
   `chat_template_kwargs: {"enable_thinking": false}` so this 0.6B model returned a
   final answer inside the short budget.

5. **QwenPaw connection tests** (provider-level and model-level):

   ```text
   POST /api/models/qwenpaw-local/test
   {"success":true,"message":"Connection successful",...}

   POST /api/models/qwenpaw-local/models/test
   {"model_id":"<isolated model dir>"}
   {"success":true,"message":"Model connection successful","status":"available",
    "http_status":null,"retryable":false,
    "checked_at":"2026-12-26T13:14:37.111494+00:00","verification":"live"}
   ```

   The QwenPaw Local card in the Console is an embedded local provider and exposes only
   **Models** (no connection-test button), so the connection tests above are the actual
   API calls, not a UI capture.

6. **Chat page** — the Console Chat page had `mlx-community/Qwen3-0.6B-4bit` selected
   as the chat model and completed two turns through the `qwenpaw-local` provider:

   | time (Asia/Tokyo) | role | content |
   | --- | --- | --- |
   | 22:09:01 | user | `Hello! Please reply in one short sentence.` |
   | 22:09:06 | assistant | `Hello! Please reply in one short sentence.` |
   | 22:14:58 | user | `What is the capital of France? Answer in one short sentence.` |
   | 22:15:01 | assistant | `France's capital is Paris.` |

   The app logged the corresponding completed turns:

   ```text
   console turn usage: prompt_tokens=14751 completion_tokens=251 total_tokens=15002
   console stream done: event_count=257 has_response=True
   console turn usage: prompt_tokens=14783 completion_tokens=67 total_tokens=14850
   console stream done: event_count=73 has_response=True
   ```

   The MLX server log contains matching `POST /v1/chat/completions HTTP/1.1 200`
   requests at 22:09:01/22:09:02 and 22:14:59, and the persisted chat records show the
   same token usage (`input_tokens`/`output_tokens` 14751/251 and 14783/67).

## Screenshots in this bundle

- `8647-mlx-proof-chat.png` — Chat page with both completed turns and the
  `mlx-community/Qwen3-0.6B-4bit` model selected (name truncated in the composer).
- `8647-mlx-proof-chat-model.png` — the same conversation with the model selector open,
  showing the full `mlx-community/Qwen3-0.6B-4bit` model id.
- `8647-mlx-proof-runtime.png` — Settings → Models → Local & Custom → QwenPaw Local:
  MLX engine selected, **Installed**, **Running**, current served model
  `Qwen3-0.6B-4bit`.
- `8647-mlx-proof-settings.png` — Settings → Models: chat model is
  `QwenPaw Local / mlx-community/Qwen3-0.6B-4bit`, QwenPaw Local is **Ready**.

The Console UI screenshots come from #8648 (`77b3ab0cc`) merged into the #8647 backend
(`35e35100e`) for this run, following the PR dependency order (#8647 merges before
#8648). No API keys, accounts, or host identifiers are shown; the only local addresses
visible are the loopback endpoints.

Limitations: this is evidence from one Apple Silicon machine and one small model
(`Qwen3-0.6B-4bit`); it does not cover other hardware, larger models, or tool-heavy
agent behavior. No cloud provider was configured or called.
