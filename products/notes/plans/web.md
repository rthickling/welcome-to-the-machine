# Browser-Hosted WebAssembly Plan

The Notes browser application lives in `notes-web.wasm`. Write its binary
WebAssembly opcodes directly. The existing browser page lets you test the
application interactively.

## Goal

Provide the same core notes behavior in a browser-hosted environment:

- editor pane
- note list pane
- pointer selection
- keyboard editing
- save current note
- normal printable ASCII input, including uppercase letters and shifted symbols
- simple pane borders with readable foreground/background colours

## Current artifact

`notes-web.wasm` is the full Notes **product** for the browser target: UI,
records, sort, delete, and hit-testing all run inside Wasm. It imports only
`present` (framebuffer blit) and `rewrite` (opaque persist); `save` may be a
host no-op.

## Product policy for web

The committed in-repo deliverable stays:

- a Wasm binary
- a machine-code test
- matching Markdown documentation

Use the existing [browser test page](../runners/web/notes-web-runner.html.md)
unchanged. The [contribution rules](../../../docs/rules.md) prohibit writing
or modifying JavaScript, including test code.

## Required behavior contract

Host glue may only provide:

- canvas blit of the Wasm framebuffer (`present`)
- opaque persistence of a byte range (`rewrite`)
- keyboard / pointer forwarding into `key` / `click`

All two-pane UI, hit-testing, editing, sorting, and record layout live in Wasm.

## Storage

The host stores an opaque blob of packed **68-byte** records. Interpretation of
that blob is solely the Wasm module’s job.

## Testing

1. **Structural (no browser):** `test-notes-web` anchors magic, imports/exports,
   and label bytes. Prefer this for routine regression.
2. **Interactive (browser test harness):** serve with `run_notes` and open
   `notes-web-runner.html` to manually exercise UI, input, save, and delete.

The Wasm verifier should structurally anchor:

- exported/imported entry points used for rendering and keyboard input
- printable ASCII input handling, including Shift-derived uppercase/symbols
- border and colour constants exposed to or consumed by the host bridge
