---
name: wang-ringbuffer
description: "Use a fixed-capacity overwrite FIFO ring for bounded event histories."
---

<!-- wang-library-agent-skill:v1 -->
# wang-ringbuffer

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-ringbuffer`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `b85bb297a0cedcc727a8705133bad8817774f02d` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `ringbuffer = { git = "https://github.com/neko233-com/wang-ringbuffer", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import ringbuffer;`. Do not silently update an existing lock.

## Choose the API

`New`, `Push`, `Pop`, `Peek`, `Len`, `IsFull`

- Check capacity and IsEmpty before consuming; verify overwrite ordering with a small deterministic sequence.

## Boundaries

- Overwrite discards the oldest item by design, not a lossless queue or synchronized ring.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Ringbuffer.test.wang`.
- Example from repo root: `wang test tests/Ringbuffer.test.wang --strict -j 1` and `wang test tests/Ringbuffer.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
