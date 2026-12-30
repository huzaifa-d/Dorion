# Repository guidance

## Build and checks

Run commands from the repository root unless noted otherwise. Use the pnpm
version in `package.json`'s `packageManager` and the Rust toolchain required by
`src-tauri\Cargo.toml`; CI toolchain/system dependencies are recorded in
`.github\actions\setup-build\action.yml`. The application and updater are separate
Cargo packages, with separate manifests and lockfiles.

| Task | Command |
| --- | --- |
| Install JavaScript dependencies | `pnpm install` |
| Refresh the bundled Shelter fallback | `pnpm shupdate` |
| Build HTML/assets and injected scripts | `pnpm build:js` |
| Build and stage the updater | `pnpm build:updater` |
| Run the desktop app in development | `pnpm dev` |
| Build the desktop application/bundles | `pnpm tauri build` |
| Lint injected TypeScript | `pnpm lint` |
| Check application Rust formatting | `cargo fmt --manifest-path .\src-tauri\Cargo.toml --all -- --check` |
| Check updater Rust formatting | `cargo fmt --manifest-path .\updater\Cargo.toml --all -- --check` |
| Check application/updater with Clippy | `pnpm clippy` / `pnpm clippy:updater` |
| Format application/updater sources | `pnpm format` / `pnpm format:updater` |

Build the updater and refresh the Shelter fallback before packaging, as described
in `README.md`. `pnpm dev` rebuilds JavaScript before launching Tauri; bare
`pnpm tauri dev` does not. `pnpm format` formats Rust and `src`, not all injected
TypeScript or local plugins. Clippy scripts use `--no-default-features`; backend
CI builds the JavaScript assets first and stages an updater resource.

The updater build script uses shell `cp` and an extensionless source filename.
For native Windows PowerShell, its build/staging equivalent is:

```powershell
cargo build --manifest-path .\updater\Cargo.toml --release
Copy-Item .\updater\target\release\updater.exe .\src-tauri\updater.exe
```

For Linux packaging, pass `src-tauri\tauri.linux.conf.json` to Tauri's `-c` option,
using the host shell's path syntax. This configuration stages CEF through
`scripts\bundle-cef.sh`. Shared/system CEF options are documented in
`README.md`'s **Shared CEF** section.

### Focused tests

These are Node's built-in test suites, not pnpm test scripts:

```powershell
node --test .\src-tauri\injection\shared\branding.test.mjs
node --test .\themes\alpine-crimson\Alpine-Crimson.test.mjs
node --test .\plugins\recent-reactions\Recent-Reactions.test.cjs
node --test --test-name-pattern="status" .\themes\alpine-crimson\Alpine-Crimson.test.mjs
```

`plugins\embed-dismissal\Hide-Embeds.test.js` instead exports a Playwright browser
check. Follow its README's **Synthetic browser checks**: serve that plugin's
directory on loopback, run the exported check with an isolated `playwright-cli`
session, then close the browser and server. Syntax-only checks use
`node --check .\plugins\embed-dismissal\Hide-Embeds.js`.

For manual desktop testing, `CONTRIBUTING.md` describes
`.\setup_portable_debug.cmd` (Windows) or `setup_portable_debug.sh` (Unix).
The `.portable` marker beside the executable isolates configuration, plugins and
themes from the installed app. The default single-instance handler otherwise
focuses an existing instance instead of starting a second one.

## Architecture

- **Desktop host:** `src-tauri\src\main.rs` owns startup, window lifecycle,
  platform configuration and the Tauri command registry. The main window loads
  the external Discord app URL selected by `util\url.rs`; `src` is bundled support
  HTML/CSS, not the implementation of Discord's interface. Windows/macOS use
  `tauri::Wry`; Linux uses the `crate::Runtime` alias for `tauri_runtime_cef`.
  Keep native window/app signatures compatible with that alias and preserve
  platform/feature gates. Default optional features are `rpc`, `blur`, `hotkeys`;
  RPC and global hotkey implementations also have macOS exclusions.
- **Injection pipeline:** `pnpm build:js` builds support assets into
  `src-tauri\html` and bundles `preinject.ts`/`postinject.ts` into their `_min.js`
  outputs. Rust embeds these outputs using `include_flate`. Preinjection installs
  browser API bridges, reads configuration, registers Shelter injector plugins
  and loads non-preload local plugins. Postinjection installs UI helpers and
  receives theme code through the literal `/*! __THEMES__ */` marker replaced by
  `injection\injection_runner.rs`. Edit source scripts, not generated bundles;
  preserve that marker and the `js_context_loaded` handshake.
- **Shelter boundary:** `injection\client_mod.rs` fetches client mods and ensures
  Shelter is enabled, using a bundled Shelter fallback when downloading fails.
  `preinject.ts` declares the built-in injector plugins, but their settings UI
  and complex Discord patches live in `SpikeHD/shelter-plugins`. Changes to
  settings or notification behavior may require that repository as well as the
  native command here. Follow `CONTRIBUTING.md`'s separate plugin-testing flow
  and link companion PRs when both repositories change.
- **Local customisations:** The Alpine Crimson stylesheet owns appearance;
  its companion script owns target marking and pointer coordinates. The embed
  dismissal and recent-reactions scripts are independently installed local
  plugins, not bundled into the app by the Tauri build. Theme-only/plugin-only
  changes therefore need packaging/copying to the active data directory, not a
  desktop rebuild. Application branding and the integrated Windows titlebar
  require the custom application build.
- **Updater:** `src-tauri\src\release.rs` checks the upstream Dorion release and
  launches the separately packaged updater executable. `updater\src` downloads
  and installs releases; changing the fork's branding does not change that
  upstream release source.

## Repository-specific conventions

- The Rust/JavaScript bridge is a shared contract: commands must be registered
  in `main.rs` and match `window.__TAURI__.core.invoke` callers. Browser bridge
  types live in `src-tauri\injection\global.d.ts`. Configuration fields use
  snake_case, are optional for backward compatibility, and are merged with
  defaults in `config.rs`. Adding a field requires its default and merge entry.
  Use the configuration write commands to update both disk and `CONFIG_CACHE`;
  editing a running app's JSON alone can be overwritten by cached/UI state.
- Resolve runtime paths through `util\paths.rs`. On installed Windows builds,
  configuration/logs live under `%APPDATA%\dorion`, but plugins/themes live
  under `%USERPROFILE%\dorion`. Portable paths are relative to the executable.
  Profiles select browser data independently of the shared plugin/theme folders;
  the `--profile` argument overrides configuration for browser data selection.
- Local `plugins.json` is keyed by JavaScript filename and stores `name`,
  `enabled`, `preload`. Discovery creates disabled entries. Merge registrations
  rather than replacing the file. The repository's optional UI plugins require
  `preload: false`; preload plugins run earlier during native configuration.
- Local plugins are self-executing scripts that call their prior window cleanup
  hook before reinstalling. Preserve observer/listener/timer teardown and restore
  modified native UI on cleanup or unavailable dependencies. Recent reactions
  uses Shelter's React/Flux/native helpers, records only confirmed own
  `MESSAGE_REACTION_ADD` events and stores per-account emoji records, not message
  contents or channel/message identifiers. Embed dismissal is page-memory-only.
- Discord owns the live DOM and can change its hashed classes and accessible
  labels independently of this repository. Use the existing scoped selectors
  and `data-*` markers; verify actual DOM behavior as well as mocked tests.
  The halo accepts both `NAME (direct message)` and status-suffixed labels,
  marks only the configured row, and lets CSS own selected/hover appearance.
  Escape configured names with `CSS.escape`; keep committed examples fictional.
- Package Alpine Crimson with its `Build-AlpineCrimson.ps1 -OutputPath <destination>`
  script; it embeds wallpaper and cursor assets into CSS.
  Keep the packaged output separate from source assets. Preserve the custom
  cursor's `(26, 10)` hotspot and the theme/companion responsibility split.
- Desktop notifications cross the Shelter notification plugin and native
  `util\notifications.rs`; the browser `Notification` constructor is deliberately
  stubbed in `shared\recreate.ts`. Windows toasts use the configured application
  identifier and matching Start Menu shortcut registered by `winrt_identity.rs`.
  Check the live desktop-notification setting and identity before treating a
  missing toast as a native backend bug.
- Injected TypeScript follows the ESLint configuration: two-space indentation,
  single quotes and no semicolons. `CONTRIBUTING.md` asks for one feature/change
  per PR and linked Shelter PRs for cross-repository changes.
