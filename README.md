# shed-mobile

A native Flutter fat-client for [shed](https://github.com/charliek/shed) servers.
The device talks **directly** to shed servers over Tailscale — there is no
orchestrator process to run. Targets: macOS + Linux desktop, and Android.

- Pinned-TLS HTTPS to each shed's control API (self-signed cert, sha256 leaf pin)
- SSH (dartssh2) for control-token mint (`_bootstrap`), the tunnel to each
  origin's `roost-session` (agent sessions are roost tabs), and an in-app
  terminal (`tmux attach`)
- One per-device ed25519 key (generated in-app on mobile, or reuse `~/.ssh` on
  desktop), trusted via GitHub (`auth.ssh.github_users`)

See [`docs/PLAN.md`](docs/PLAN.md) for the architecture + milestone plan and
[`PROGRESS.md`](PROGRESS.md) for live build status.

## Status

| Milestone | What | State |
|---|---|---|
| M0 | SSH mint + pinned-TLS transport | ✅ |
| M1 | Server management + shed CRUD + create (SSE) | ✅ |
| M2 | RC sessions via `shed-ext-rc` (create/list/kill, claude.ai URL) | ✅ |
| M3 | In-app terminal (xterm ↔ `tmux attach` PTY) | ✅ |
| M4 | Android port + in-app keygen + foreground service | ✅ code · ⛔ on-device accept |
| M5 | Release builds + signing scaffold + docs | ✅ (signing/notarization = human gate) |

## Develop

```bash
make check          # pub get + format check + analyze + test (the CI gate)
flutter run -d macos          # or: -d linux
```

Requires Flutter 3.47.8 (Dart 3.13), pinned in `.mise.toml`: `mise install` gets it, and with mise activated in your shell it is the `flutter` on PATH here.

**Rust toolchain required.** The client core is Rust, so builds now need
[rustup](https://rustup.rs/). The exact version is pinned in
`rust/rust-toolchain.toml`; it auto-resolves on first `cargo` use, and the
vendored cargokit build_tool is locally patched to read that same
`channel = "…"` pin so the platform builds (macOS/Linux/Android, via
`rustup run <version> cargo …`) use it too — the pin genuinely governs every
build, dev and CI (dev == CI).
Regenerating the bridge glue is a two-step codegen — `make frb-gen` (see below).

### Rust bridge codegen (two-step)

The client core is shared Rust (`rust/src/api/*.rs`), depending on four shed
crates pinned to the same git rev — `shed-core`, `shed-lane` (the lane
contract, the `/` menu and the craze row fold), `shed-roost` and `shed-craze`
(the one agent lane; the opencode lane is gone, and so are the `shed-app` and
`shed-opencode` crates) — reached over
`flutter_rust_bridge`
**2.13.0-beta.5**. FRB 2.13 renders
fielded Rust enums as Dart **sealed classes** (via `freezed`), so regenerating is
TWO steps, always in this order after any `rust/src/api` change:

```bash
make frb-gen        # runs both steps below in order
# equivalently:
flutter_rust_bridge_codegen generate    # 1. Rust API -> lib/src/rust/*.dart
                                         #    (emits @freezed sealed-class sources)
dart run build_runner build              # 2. expands them into *.freezed.dart
```

Both outputs are committed; CI re-runs step 1 from a clean checkout and asserts no
diff. The `flutter_rust_bridge` pub package, the Rust `flutter_rust_bridge` crate,
and the `flutter_rust_bridge_codegen` binary are pinned to the SAME version. Local
sibling-checkout dev builds against `../shed/crates` via a gitignored
`rust/.cargo/config.toml` (`[patch]`) — copy `rust/.cargo/config.toml.template` to
enable it; the committed `Cargo.lock` always resolves the canonical `git+rev`.

A fifth git dependency, `roost-ipc` (roost's own IPC crate), is pinned
**separately and must stay in lockstep with the rev shed's workspace pins
for `shed-roost`** (`[workspace.dependencies]` in shed's `crates/Cargo.toml`;
`shed-roost` is the only shed crate that links it) — both link the same IPC
wire, and a mismatch is not just a style nit: cargo unifies git deps on
`(url, rev)`, so a `roost-ipc` rev that disagrees with shed-roost's produces TWO copies of the crate in one dependency
graph and `TabOpenParams`/`remote_command` stop type-checking. Bumping
`roost-ipc` is therefore a two-file edit done together with the `shed-core`/
`shed-lane`/`shed-roost`/`shed-craze` bump, and `scripts/check-lock-rev.sh` asserts the committed lock
agrees (belt-and-braces to the compile failure, which is the real gate).

**Install `cargo-expand` with the PINNED toolchain.**
`flutter_rust_bridge_codegen generate` shells out to `cargo expand`, so install
it explicitly:

```bash
cargo +1.97.1 install cargo-expand --version 1.0.123 --locked
```

A plain `cargo install cargo-expand` uses whatever your *default* toolchain is,
and if that default is older than `cargo-expand`'s MSRV the install fails. The
trap is what happens next: FRB does not stop, it falls back to an older
`cargo-expand` it can find, which expands differently and produces **silently drifted**
generated glue — surfacing later as a CI `codegen-drift` diff that looks like a
code problem. Pin the version too (CI pins `1.0.123`); an unpinned install is the
same drift source with a different cause.

### The gate

```bash
make check        # pub get + lock-rev + format + analyze + flutter test + cargo test
make check-lock   # just the lock-rev guard
make cargo-test   # just the Rust bridge-crate tests
```

`make check` includes the Rust bridge crate: half the app's behaviour (the whole
credential/transport layer) lives in `rust/src/api/` and `flutter test` cannot
see any of it. CI runs `cargo test --locked`; with the local `[patch]` active,
`make cargo-test` drops `--locked` (the patch resolves to paths the committed
lock cannot name) and says so.

### Drive / smoke-test (desktop)

A headless Marionette skill drives the debug app like a user:

```bash
./.claude/skills/drive-shed-mobile/scripts/launch-and-connect.sh macos
# then: marionette -i shed-mobile tap --key servers-add   (etc.)
```

Real-shed end-to-end probes (not run in CI):

```bash
dart run tool/e2e_list.dart      # mint → pin → list sheds
dart run tool/e2e_pty.dart <slug>  # attach a PTY, echo round-trip, resize, detach
```

## Build & release

Debug/release builds for each platform:

```bash
flutter build macos --release        # build/macos/Build/Products/Release/shed_mobile.app
flutter build linux --release
flutter build apk   --release        # build/app/outputs/flutter-apk/app-release.apk
```

Release builds tree-shake the debug-only Marionette instrumentation
(`kDebugMode`-gated) out of the binary.

### Android signing (release)

Signed with the same upload keystore as tapper. `android/app/build.gradle.kts`
(pattern copied from tapper) resolves a release key from two sources, both
gitignored; with neither, release falls back to the **debug** key so local
sideload builds still work.

- **Local:** `android/app/upload-keystore.jks` + `android/key.properties`:

  ```properties
  storeFile=upload-keystore.jks
  storePassword=…
  keyAlias=upload
  keyPassword=…
  ```

- **CI:** `KEYSTORE_PATH` / `KEYSTORE_PASSWORD` / `KEY_ALIAS` / `KEY_PASSWORD`
  environment variables.

### ⛔ Human gates (need credentials / hardware)

- **Android on-device acceptance:** generate the device key in-app → trust its
  public half on the shed → connect → full flow on a real device. Two ways to
  trust the key:
  - **GitHub:** paste it into Settings → SSH and GPG keys (~1h propagation); the
    shed pulls it via `auth.ssh.github_users`.
  - **Local (no GitHub):** add it to the shed-server's `auth.ssh.authorized_keys`
    (e.g. `/opt/homebrew/etc/shed/server.yaml`) and `brew services restart shed`.
    Validated end-to-end on the Pixel 8 emulator (onboarding keygen → key in local
    config → mint → list → start → RC → terminal), reaching the host shed at
    `10.0.2.2:2222`.
- **macOS signing / notarization (deployment only, NOT needed now):** needs an
  Apple Developer certificate, and only to distribute the `.app` to other Macs
  (Gatekeeper) or to use the macOS Keychain. Local use runs unsigned via
  `flutter run` — the app deliberately uses a 0600 `FileSecretStore` (not the
  Keychain) so no signing cert is required for development.
- **Foreground-service background survival:** the keep-alive FGS can only be
  validated on a real Android device (battery-opt prompt, doze behavior).

### Deferred (not in scope)

GitHub repo picker (OAuth / public), `machine:` SSH targets, and iOS — the
architecture leaves seams for these, but they are not built.

Private, sideload-only — not for any app store.
