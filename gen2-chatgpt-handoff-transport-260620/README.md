# Gen2 ChatGPT Handoff Transport 260620

Temporary GitHub-backed transport surface for the Gen1 -> Gen2 ChatGPT handoff when ChatGPT Project Source file upload is unavailable.

Use `HANDOFF_BUNDLE.md` as the source bundle. It contains the fixed revisioned handoff files and hashes.

Authority boundaries:

- This branch is temporary transport/backup, not canonical acceptance.
- This is not semantic approval, completion approval, merge approval, or SSOT write approval.
- Gen1 retains semantic review and readback gates.
- Gen2 impl-work must return `GEN2_IMPL_WORK_READBACK.json` first.
- Inline source body, thread attachment fallback, and base64 fallback remain forbidden.

Expected first action for Gen2 impl-work:

1. Read `HANDOFF_BUNDLE.md`.
2. Read `IMPL_WORK_INITIAL_PROMPT.md`.
3. Return `GEN2_IMPL_WORK_READBACK.json` only.
