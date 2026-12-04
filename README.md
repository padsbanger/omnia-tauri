# Omnia Tauri

![Omnia workspace: matrix, single and column layouts](marketing/cards/hero.png)

Omnia hosts third-party websites in independent persistent native webviews. This repository ports the React interface from [padsbanger/omnia](https://github.com/padsbanger/omnia/tree/4c76ff5bd8d574448ec2c99d890373a64059c287) v0.11.0 to Tauri 2 and Rust. It is not an API replacement for those websites.

Windows and Linux have separate native fixture evidence. Linux was exercised on Hyprland Wayland and its Xwayland server; macOS remains unverified. This is a runnable migration with explicit remaining provider/platform gaps, not a claim of full Electron/Castlabs parity. See [parity](docs/parity.md) and [platform support](docs/platform-support.md).

Screenshots, social cards and a ready-made landing page live in the [marketing kit](marketing/MARKETING.md) (`marketing/landing.html`).

## Showcase

**Omnia** is a desktop workspace for people whose day happens inside web apps:
Gmail, Slack, Discord, Telegram, Teams, TradingView and custom internal tools all
live in one window. Every route is a real native child webview with its own
persistent, isolated browser session — two accounts of the same service stay two
accounts, logins survive restarts, and clearing one route never touches another.
Switch between single, column and matrix layouts; unread badges surface from page
titles; hibernation frees resources while keeping sessions restorable.

This repository is a **native-runtime migration, not a redesign**: the original
Electron/React application ([padsbanger/omnia](https://github.com/padsbanger/omnia/tree/4c76ff5bd8d574448ec2c99d890373a64059c287),
v0.11.0) was ported to Tauri 2 and Rust. The React UI and domain logic were
retained; Electron-specific boundaries were replaced with focused Rust services
that own webview lifecycle, profiles, credentials, API access, navigation policy
and platform integration. No Electron, no bundled Chromium, no Node sidecar.

### Tech stack

| Layer | Stack |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, React Router 7, Zustand 5, HeroUI 3, Tailwind CSS 4 |
| Native runtime | Tauri 2.12.4 (pinned `unstable` multiwebview feature), Wry 0.57, tauri-build 2.7.3, Rust 1.98 |
| Rust services | `runtime` (lifecycle/layout), `workspace`/`profiles`/`persistence`, `auth`/`api`/`config`, `security`/`permissions`, `unread`, `downloads`, `platform`, `vault` (RustCrypto) |
| Web engines | WebView2 (Windows), WebKitGTK (Linux), WKWebView (macOS 14+) — one app, three engines |
| Auth & API | Authentik OIDC Authorization Code + PKCE (S256), OS credential store, single-flight refresh, unchanged `/routes` contract |
| Tests & QA | Vitest + Testing Library (135 tests, coverage, CRAP ≤ 8), Rust unit tests (35), `cargo fmt` / `clippy -D warnings`, Playwright-over-CDP native smoke |
| CI & packaging | GitHub Actions on Windows/Linux/macOS; MSI, NSIS, DMG, DEB, RPM and AppImage bundles; locked `Cargo.lock` + `package-lock.json` |

### Engineering highlights

- **Native multiwebview runtime.** Genuine child webviews (never iframes) with
  serialized per-route lifecycle, logical bounds and explicit DPI conversion,
  generation tags that reject stale title/unread/geometry events, and distinct
  hidden vs. hibernated states. Switching routes does not recreate all views.
- **Session isolation.** Per-route data-store identifiers and account-scoped
  profile paths; targeted session clearing, restart recovery journals, and no
  reuse of Electron Chromium profile directories.
- **Security boundary.** Only the trusted local shell receives management
  capabilities; each Rust command also validates the native caller label, and
  route actions are restricted to known route IDs. Parsed URLs with
  boundary-safe hostname matching govern redirects, popups and external
  protocols. Untrusted pages/popups get no filesystem, shell, auth or route
  management access; OIDC tokens stay in Rust and the OS credential store,
  never in Zustand, localStorage or frontend events.
- **Auth & offline behavior.** Exact callback/state validation, single-flight
  token refresh, and a versioned, account-scoped offline workspace cache with
  bounded reconciliation instead of an invented sync queue.
- **Verification culture.** Real Windows WebView2 smoke tests driven over CDP
  with deterministic HTTP/OIDC fixtures, plus `docs/parity.md` and
  `docs/platform-support.md` that label every feature implemented-and-tested,
  implemented-unverified, blocked or unsupported. Windows is exercised with
  packaged installers; Linux has explicit fixture evidence (Wayland/Xwayland);
  macOS runtime, provider logins and DRM playback remain unverified.

### Screenshots

Captured from the running Windows WebView2 build against deterministic local
fixtures. Route pages are labeled placeholders; the sidebar demonstrates the
shipped service presets. Full-resolution PNGs, social cards and a landing page
are in the [marketing kit](marketing/MARKETING.md).

| | |
| --- | --- |
| <img src="marketing/screenshots/01-sign-in.png" width="380" alt="Sign-in screen"><br>**Sign-in** — OIDC account login | <img src="marketing/screenshots/02-single-gmail.png" width="380" alt="Single layout"><br>**Single** — focused route with unread badges |
| <img src="marketing/screenshots/03-columns.png" width="380" alt="Columns layout"><br>**Columns** — side-by-side routes, independent profiles | <img src="marketing/screenshots/04-matrix.png" width="380" alt="Matrix layout"><br>**Matrix** — six live sessions at a glance |
| <img src="marketing/screenshots/05-manage-routes.png" width="380" alt="Manage routes drawer"><br>**Manage routes** — rename, reorder, hibernate, clear sessions | <img src="marketing/screenshots/06-settings.png" width="380" alt="Settings drawer"><br>**Settings** — startup, vault and preferences |

## Run

**Vaultwarden:** configure and unlock your personal vault under **Settings →
Vaultwarden**. The URL is stored locally per Omnia account, with no default
server. While unlocked, a vault icon appears in the sidebar. It is enabled only
when saved logins match the active HTTPS route; click it and choose a login to
fill. It never submits the form. See
[setup, supported authentication and test evidence](docs/vaultwarden.md).
Shared vaults, service-popup filling and some authentication methods are not yet
supported; real-account behavior remains unverified.

Install Node.js 24, Rust 1.98, and the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/). On Windows select the MSVC Rust toolchain, install Visual Studio C++ Build Tools and WebView2 Evergreen. On Linux install WebKitGTK 4.1, GTK 3, OpenSSL/DBus development packages and build tools. macOS requires Xcode command-line tools; this app requires macOS 14 or newer for independent persistent data stores.

```powershell
npm.cmd ci
npm.cmd start
```

On shells without PowerShell's execution-policy restriction, use `npm` instead of `npm.cmd`. `npm run dev` starts only Vite; use `npm start` for the functional desktop application.

```powershell
npm.cmd run build
npm.cmd run native:build
```

Native outputs are under `src-tauri/target/release/`; Windows bundles are in `bundle/msi/` and `bundle/nsis/`. Builds do not install the app, register the `omnia:` protocol, change autostart, or publish anything. Unsigned packages require normal platform trust handling. Signing/notarization and updater infrastructure are optional and are not configured.

CI uploads finished installers only. Every Actions artifact includes the version read from the checked-out app, including verification-only builds and native test evidence. For 0.12.2, Linux downloads are separate `omnia-0.12.2-Linux-deb`, `omnia-0.12.2-Linux-rpm`, and `omnia-0.12.2-Linux-AppImage` artifacts; Windows/macOS downloads are `omnia-0.12.2-Windows` and `omnia-0.12.2-macOS`. Choose one for your distribution. DEB/RPM use system WebKitGTK/GTK packages, while AppImage bundles these libraries and is consequently larger. Unpacked `AppDir` and package staging directories stay out of downloads. Windows retains MSI/NSIS installers; macOS uploads the DMG. Installer filenames already include the version and retain it when attached to releases.

Release builds use size optimization, ThinLTO, one codegen unit and symbol stripping, following [Tauri's size guidance](https://v2.tauri.app/concept/size/) and [Cargo's profiles reference](https://doc.rust-lang.org/cargo/reference/profiles.html). Panic unwinding is preserved. Development builds retain their normal debugging configuration. Release compilation can take longer, and stripped release binaries provide less detailed crash symbols; for diagnostic builds override `CARGO_PROFILE_RELEASE_STRIP=none` and `CARGO_PROFILE_RELEASE_DEBUG=1` in the build environment. Local before/after measurements are in [bundle size evidence](docs/evidence/linux-bundle-size.json).

Current prepared version: **0.12.2**. See the [release notes](docs/releases/0.12.2.md).

## Release downloads

Actions artifacts are temporary build downloads; release assets are uploaded separately with [GitHub CLI](https://cli.github.com/manual/gh_release_upload). After this workflow change is pushed, publishing a GitHub release whose tag includes it triggers verification and builds for all three platforms. A final job attaches DEB, RPM, AppImage, MSI, NSIS EXE and DMG installers to that existing release after every build and frontend check succeeds. It builds the tag's exact commit, validates that the tag (with optional `v` prefix) matches all three app version files, and grants write permission only to the upload job. Ordinary pushes, pull requests and verification-only manual runs never upload release assets.

For an already-published release such as `0.11.0`, open **Actions → Verify and build → Run workflow**, select **main** (containing the updated workflow), and set **release_tag** to **0.11.0**. The workflow still builds the `0.11.0` tag, not main. Alternatively:

```sh
gh workflow run verify.yml --repo padsbanger/omnia-tauri --ref main -f release_tag=0.11.0
```

Leave `release_tag` empty for verification without uploading. A retry replaces assets with matching installer names (`--clobber`); it does not create/publish a release, move a tag, or change release notes. The repository's built-in `GITHUB_TOKEN` is sufficient; no personal access token is required. Release uploads are configured but must be exercised on GitHub to verify end-to-end delivery.

## Verify

```powershell
npm.cmd run lint
npm.cmd run typecheck
npm.cmd run test:coverage
npm.cmd run crap
npm.cmd run native:check
npm.cmd run native:test
npm.cmd run native:lint
npm.cmd run smoke
```

Run coverage before CRAP; CRAP reuses that coverage. Threshold is 8; normal application code is included. The current analyzer warns about a few ambiguous nested callback coverage mappings; the warnings are recorded in the verification evidence. `npm run smoke` builds an embedded-assets debug executable and drives actual Windows WebView2 instances with Playwright over CDP. No separate Chromium is launched. The Node fixture is test tooling, never an application sidecar. Ports 7890, 9222–9226 and 9323–9326 must be free. It uses a separate smoke profile root and synthetic credentials in a fixture-specific credential-store namespace. It logs out at the end, does not alter autostart or protocol registration, and writes `reports/native-smoke.json`.

## Architecture

- `src/renderer/`: retained HeroUI/Tailwind/React components, presentation-only Zustand stores, coordinated native layout and a typed `native.ts` bridge. No tokens or workspace ownership are persisted in the frontend.
- `src/common/`: retained domain models, route mappings, URL/favicon utilities and behavioral tests. MIT attribution is in `LICENSE`.
- `src-tauri/src/runtime.rs`: serialized route lifecycle, stable native labels, view generations and logical bounds. Hidden views remain alive; hibernation destroys a view.
- `profiles.rs`, `persistence.rs`, `workspace.rs`: account-scoped profile identifiers, versioned atomic JSON caches and cleanup recovery.
- `auth.rs`, `api.rs`, `config.rs`: OIDC/PKCE, native secret ownership, single-flight refresh, exact callbacks, unchanged `/routes` CRUD contract, runtime configuration.
- `security.rs`, `permissions.rs`, `unread.rs`, `platform.rs`: navigation, caller checks, Windows per-origin media/notification policy, unread arbitration, badges and autostart.
- `downloads.rs`: hosted-page and popup downloads, safe collision handling, OS Downloads destinations and bounded shell status events.

Tauri `2.12.4` explicitly enables its `unstable` multiwebview feature; `tauri-build 2.7.3`, Wry `0.57.0` and the resolved graph are locked. Child views are genuine native webviews, not iframes. The trusted shell alone receives management permissions, and every custom management command additionally validates its native caller label and local origin. Remote route capabilities expose bounded unread/favicon hints whose identity is derived from the native view. Telegram Web additionally receives narrow compatibility handlers for safe link navigation (including a URL-only inline adapter for its plugin:shell|open calls), checked against its HTTPS origin and exact live route label. Popups receive no management permissions. Authentication responses are processed in Rust, not globally broadcast as URL events.

On Windows, drawers render in the transparent trusted shell, raised above the native route views. Websites remain visible and live beneath the translucent backdrop; closing the drawer restores website focus without recreating views. Linux/macOS retain the hide/show drawer path pending native compositing verification. All non-hibernated routes are retained, including background routes. Memory displays are omitted; no performance advantage is asserted.

Drag a service in the sidebar, or its grip in Manage routes, to reorder it. The blue line marks insertion before/after a route. Alt+Up/Down also moves a focused route or grip. Order is saved locally and to the backend when online; offline changes stay local without a queued server sync.

## Configuration

Runtime environment overrides `config.json` in the app data root, which overrides hosted defaults. `.env` is not automatically read or shipped. Use an explicit launch environment for development or place the JSON file beside the application's caches for packaged deployments.

| Environment | JSON field | Default |
| --- | --- | --- |
| `OMNIA_API_BASE_URL` | `api_base_url` | `https://omnia.zaton.net` |
| `AUTHENTIK_CLIENT_ID` | `client_id` | Source's public Omnia client ID |
| `AUTHENTIK_REDIRECT_URI` | `redirect_uri` | `omnia://auth/callback` |
| `AUTHENTIK_DISCOVERY_URL` | `discovery_url` | `https://auth.zaton.net/application/o/omnia/.well-known/openid-configuration` |
| — | `system_browser` | `false` |

Example `config.json`:

```json
{
  "api_base_url": "https://omnia.zaton.net",
  "discovery_url": "https://auth.zaton.net/application/o/omnia/.well-known/openid-configuration",
  "redirect_uri": "omnia://auth/callback",
  "system_browser": false
}
```

Endpoints require HTTPS except loopback fixtures. The exact source callback is retained. Default login uses an isolated ephemeral native window so development can coexist with Electron's protocol handler. System-browser mode requires the installed Tauri app to be explicitly registered for `omnia:`; see [migration](docs/migration.md). Raw access tokens remain in Rust memory; refresh tokens and pending PKCE state are in the OS credential store. A missing/locked credential store is an explicit error, never a plaintext fallback. Credentials are scoped to build mode and configured backend/client/discovery URLs.

App identity is `com.strielok.omnia.tauri`. On Windows the data root is `%LOCALAPPDATA%/com.strielok.omnia.tauri`; development appends `/development`, and smoke tests append `/development/smoke`. Other platforms use Tauri's app-local-data directory. Changing Omnia accounts or configured identity/backend namespaces selects a different cache/profile namespace. Electron website sessions cannot transfer; sign in to each hosted service again.

The main window remembers its normal size and maximized state across normal close/restart, in `window-state.json` under that data root. Minimizing does not replace these preferences; start-at-login minimized still takes precedence. A forced process kill may lose changes since the previous normal exit. Missing or invalid preferences use the default 1200 × 800 window. Run `npm run smoke -- --window-only` for the focused Windows native restart regression; Linux/macOS restoration and mixed-monitor DPI remain unverified.

## Troubleshooting

- If Omnia shows `Authentication HTTP 525` after the Authentik host move, check `AUTHENTIK_DISCOVERY_URL` and `discovery_url` in `config.json` for the old host. An older installed build can use the new discovery URL from the table above via `config.json`. Restart Omnia after changing it. The discovery URL scopes stored credentials and workspace profiles, so switching hosts requires signing in to Omnia again and selects a new local profile namespace.

- Hosted-site browser handoffs can be diagnosed with `diagnostics/navigation.jsonl` under the app data root. Development builds enable this bounded local trace by default; set `OMNIA_NAVIGATION_TRACE=0` to disable it, or `OMNIA_NAVIGATION_TRACE=1` to enable it in a packaged build. It records native view identifiers, destination hosts, a few known Google login paths and navigation/popup decisions. Query strings, fragments, credentials and other paths are omitted. No trace is uploaded. On Windows development the file is `%LOCALAPPDATA%/com.strielok.omnia.tauri/development/diagnostics/navigation.jsonl`.
- Gmail opening an external browser during sign-in: native traces identified missing YouTube and regional Google account hosts (`accounts.google.pl` in the reported flow). This build keeps verified Google account steps inside Google-enabled routes using a pinned list in `src/common/google_account_hosts.json`, derived from Google's official supported-domains list. Regional exceptions require exact hosts, HTTPS, port 443 and no embedded credentials; arbitrary `google.*` matches are not accepted. Actual Google account login still requires a user retry. Restart the app to reload the policy; clearing your route's session is unnecessary.
- Hosted downloads are saved to the operating system's Downloads folder. Omnia shows start/completion or failure at the top of the shell and adds ` (1)`, ` (2)`, and so on instead of overwriting an existing file. Gmail, Telegram and Messenger downloads still require provider-account smoke testing on each engine.
- A bare browser cannot invoke native operations. Launch via `npm start`.
- If PowerShell rejects `npm.ps1`, use `npm.cmd`; no execution-policy change is needed.
- A locked credential store prevents sign-in or session restoration. Unlock the platform store (Windows Credential Manager, macOS Keychain, Linux Secret Service) and retry.
- A temporary route API outage retains the last authenticated owner's cached workspace. The UI retries up to eight times at 15-second intervals, plus a network-online or manual retry. Invalid authentication clears the active session instead.
- Server mutations are not queued offline. A partially completed reorder is reported and reconciled on reconnect.
- Locked profile cleanup stays in an internal journal and is retried on restart. Never manually copy Electron profile directories into this app.
- Real provider login, media hardware, Spotify playback and cross-platform native smoke tests require the [provider checklist](docs/platform-support.md). Opening a provider page does not verify those features.

## Linux development and verification

Use the existing project, with Node 24+ and Rust 1.98+. The Linux work was run on Omarchy/Arch with Node 26.8.1, Rust 1.98.1, GTK 3.24.52 and WebKitGTK 2.52.6. The native smoke helper requires WebKitGTK ≥2.40. On Arch, the corresponding build packages are `webkit2gtk-4.1 gtk3 base-devel openssl dbus librsvg libxdo patchelf`; install distro prerequisites from the [official guide](https://v2.tauri.app/start/prerequisites/) as needed. Debian/Ubuntu prerequisites are in `.github/workflows/verify.yml`.

```sh
npm ci
npm start
npm run lint
npm run typecheck
npm run test:coverage
npm run crap
npm run native:check
npm run native:test
npm run native:lint
npm run smoke:linux
npm run native:build
```

On this host, the strict default-renderer smoke run completes its 22 functional checks but fails during WebKit/NVIDIA subprocess shutdown. Treat clean shutdown as an open platform issue; details and reproducible evidence are in [verification](docs/verification.md). The explicit rendering workaround below passed the same native suite including clean exits:

```sh
WEBKIT_DISABLE_DMABUF_RENDERER=1 npm start
WEBKIT_DISABLE_DMABUF_RENDERER=1 npm run smoke:linux
```

This bypasses WebKit's faster DMABUF rendering path; the application does not enable it automatically. It is a tested option on this host, not a universal fix or a performance claim.

Close any other Omnia Tauri process before smoke testing. `smoke:linux` builds an embedded-assets debug executable and drives the actual native WebKitGTK shell/child views on the available display. It requires a session D-Bus, an unlocked Secret Service and free fixture port 7890. It creates private temporary XDG data/config/cache storage and a fixture-specific keyring namespace, removes fixture credentials on logout, and writes `reports/native-linux.json`. It never changes your real autostart or protocol registration. The Windows command remains `npm run smoke`.

The Linux driver gives the main process eight seconds to exit and then up to 30 seconds for inherited stdout/stderr to close. Reports distinguish the parent exit from pipe-drain time; nonzero exits, signals, either deadline and fatal native diagnostics still fail the run. This avoids treating delayed pipe closure on Ubuntu runners as an application exit failure. Test the shutdown monitor without a GUI using `node --test scripts/native-process.test.mjs`.

To select the existing X11 server explicitly, run `GDK_BACKEND=x11 npm run smoke:linux`; under Hyprland that is Xwayland, not a standalone Xorg session. Keep the actual backend and monitor scales with evidence. The CI smoke job uses Xvfb and a disposable D-Bus/keyring session; CI configuration is not local evidence.

Linux routes are native WebKitGTK views placed by `geometry_linux.rs`; drawers hide route widgets while the trusted shell handles management. Clearing a session immediately rotates its profile; physical removal waits for next-startup recovery because this Tauri version retains Linux WebContexts. See [platform findings](docs/platform-support.md) and [verification](docs/verification.md) for tested scope, artifact results and remaining limitations.


Linux artifacts are `src-tauri/target/release/omnia-tauri` and DEB/RPM/AppImage files in `src-tauri/target/release/bundle/`. All three bundles were produced locally; none was installed or verified as an installed application. The optimized AppImage rendered the signed-out shell and closed cleanly using `--appimage-extract-and-run`, isolated application data and the explicit DMABUF workaround; FUSE launch and provider workflows were not tested in that package check. The host lacks a system `patchelf`; this run used an isolated extracted copy via `PATH=/tmp/omnia-build-tools/usr/bin:$PATH npm run native:build`. For a persistent build environment, provide `patchelf` on PATH. [Current sizes, hashes and launch scope](docs/evidence/linux-bundle-size.json); [original build evidence](docs/evidence/linux-artifacts.json).

### Telegram / audio crashes in older AppImages

The downloaded 0.11.0 AppImage omitted GStreamer plugins. On this host its WebKit process aborted in `MediaPlayerPrivateGStreamer::createAudioSink()` after reporting missing `autoaudiosink`; other logs report missing `appsrc`/`appsink`. The AppImage configuration now enables Tauri's [media framework bundling](https://v2.tauri.app/distribute/appimage/#multimedia-support-via-gstreamer). This increases package size. Existing downloads need replacing with a rebuilt package; deleting Telegram's session does not fix missing libraries.

Build machines need GStreamer base/good plugins and libav (`gst-plugins-base gst-plugins-good gst-libav` on Arch; `gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-libav` on Ubuntu). On Arch the linuxdeploy plugin also needs `GSTREAMER_HELPERS_DIR=/usr/lib/gstreamer-1.0` during `npm run native:build`; Ubuntu's helper location is detected by default.

Verify the finished package, using a desktop or `xvfb-run -a dbus-run-session --` in CI:

```sh
python3 scripts/check-appimage-media.py "src-tauri/target/release/bundle/appimage/Omnia Tauri_0.12.2_amd64.AppImage"
```

This requires Python 3, a C compiler, pkg-config and WebKitGTK/GStreamer development headers. It extracts into temporary storage, checks that required media elements resolve inside the package, then runs silent HTML audio and three Web Audio contexts with the bundled engine and launch hooks. It uses an ephemeral profile and isolated XDG paths. It does not test Telegram accounts, audible hardware output, calls or DRM. The graphics workaround above is a separate issue; use its explicit environment prefix if needed on the affected host.
