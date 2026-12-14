# KasSigner WebAssembly runtime

The iOS app ships its JavaScript and WebAssembly files in
`KasSigner/Resources/Web/pkg` so cloning and building the Xcode project does not
require a Rust toolchain.

The iOS application uses a single WebAssembly runtime:

- `kassee_tx` is compiled from the Rust source in `Runtime/kassee`.
- Native Swift networking handles persistent RPC subscriptions.
- The original precompiled `kassee_web` runtime has been removed.

Runtime compatibility, live synchronization, and hardware
signing validation are pending.

## Rebuilding `kassee_tx`

Install the development prerequisites once:

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-pack
```

From the repository root, run:

```bash
Runtime/kassee/build.sh
```

The script builds with `Cargo.lock`, validates the generated JavaScript, stages
all output before installation, copies only the two required `kassee_tx` files
into the app, and updates the transaction-runtime cache version in
`bridge.html`. Use `Runtime/kassee/build.sh dev` only for local debug builds.

Commit the Rust source, generated `kassee_tx` files, and matching
`bridge.html` cache-version change together.
