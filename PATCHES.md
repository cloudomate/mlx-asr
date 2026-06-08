# Fork patches

This is a fork of [Blaizzy/mlx-audio](https://github.com/Blaizzy/mlx-audio) at
**v0.4.4**, with one fix applied on top. Upstream is MIT-licensed; see `LICENSE`.

## Fix: HTTP inference fails with "There is no Stream(gpu, N) in current thread"

**Symptom.** `POST /v1/audio/transcriptions` against an MLX ASR model
(e.g. `mlx-community/Qwen3-ASR-1.7B-8bit`) returns `200 OK` with an **empty
body**, and the server log shows:

```
RuntimeError: There is no Stream(gpu, 1) in current thread.
```

The model works fine via the CLI (`python -m mlx_audio.stt.generate ...`); only
the HTTP server (`python -m mlx_audio.server`) is affected.

**Cause.** MLX streams are *thread-local*. `_preflight_model_load()` loaded the
model with `asyncio.to_thread(...)`, which runs on an arbitrary asyncio
thread-pool thread. But the actual `model.generate()` runs on the
`InferenceBroker`'s **dedicated worker thread**. `ModelProvider.load_model` is
cached, so the broker reuses the model object created on the *load* thread — and
its GPU stream is not valid on the *inference* thread.

**Fix.** Load the model on the broker's worker thread, so it is created on the
same thread that later runs inference:

- `InferenceBroker.run_on_worker(fn)` — executes a callable on the broker's
  single worker thread (via an out-of-band `_WorkerCall` queue item) and returns
  its result, re-raising exceptions. A no-op hop if already on that thread.
- `_preflight_model_load()` now loads via `broker.run_on_worker(...)` instead of
  `asyncio.to_thread(_load_model_for_inference, ...)`.

Because the chokepoint is the shared `_preflight_model_load`, this fixes STT and
TTS alike. Touched files: `mlx_audio/server_inference.py`, `mlx_audio/server.py`.

**Verified.** `POST /v1/audio/transcriptions` with `Qwen3-ASR-1.7B-8bit` now
returns the correct transcript (no empty body, no `Stream(gpu, …)` error).
