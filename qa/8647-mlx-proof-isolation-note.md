# Isolation note for the 2026-12-26 MLX run (#8647)

This note clarifies the isolation paragraph of `8647-mlx-proof-evidence.md`.

The run used a temporary QwenPaw data directory (`QWENPAW_WORKING_DIR`), a temporary
`HOME`, and an isolated copy of the bundled `local-llamacpp` plugin. No real QwenPaw
configuration, credentials, or chat history was read, and no cloud API key was
configured.

One product-side caveat: QwenPaw's plugin dependency coordination state defaults to
`~/.qwenpaw/dependency-environments` under the passwd home unless
`QWENPAW_DEPENDENCY_STATE_DIR` is set; it does not follow `HOME` or
`QWENPAW_WORKING_DIR`. During app startup the product therefore created empty
lock/lease entries there for the isolated runtime paths (the temporary merged tree and
the isolated `plugin_runtime/.../site`), and added two reader-lease files to the
pre-existing entry for the reused `qwenpaw-src/.venv/.../site-packages`. After the app
was stopped, the two newly created entries and the two added lease files were removed;
all pre-existing entries were left in place.

No QwenPaw config, credential, chat database, or model was read from the real home.
Future isolated runs should also set `QWENPAW_DEPENDENCY_STATE_DIR` to a temporary
directory.

The screenshots and API outputs in this bundle are unaffected by this coordination
bookkeeping.
