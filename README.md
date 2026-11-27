<p align="center">
  <img src="docs/images/readme/icon.png" width="128" alt="Magi icon">
</p>

<h1 align="center">Magi</h1>

<p align="center">
  Find a file by what it contains or shows, not what it is called.<br>
  Local, on-device semantic search for Windows, macOS and Linux.
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2024-orange?logo=rust">
  <img alt="Platforms" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-lightgrey">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="Local first" src="https://img.shields.io/badge/on--device-no%20telemetry-green">
</p>

<p align="center">
  <img src="docs/images/readme/search-meaning-dark.png" width="820" alt="Searching 'when do I have to pay the rent' finds the lease, even in Spanish">
</p>

Magi indexes the folders you choose (text, code, PDFs, Office documents,
images via OCR and visual embeddings, QR codes) and lets you search by meaning.
Press a hotkey, type what you remember, open or reveal the file, and get back
to work. It works in English and Spanish.

## Features

- **Hybrid search.** Keyword (FTS5) and vector search merged into one ranked
  list, with snippets and highlighted matches.
- **Search by meaning.** "when do I have to pay the rent" finds the lease, and
  its Spanish twin, without sharing a word.
- **Find photos by what they show.** "dog playing on the sand" returns the
  right pictures, with weaker matches tucked away.
- **Text inside images.** OCR makes screenshots, scans and photos searchable;
  QR codes are decoded too.
- **Ask Magi (optional).** Ask a question about the files you pick and get an
  answer that shows which ones it used. Signed-in only, never automatic.
- **Stays out of the way.** Tray or menu-bar icon, global hotkey, single
  instance, light and dark themes.
- **Private by design.** Read-only on your folders, no telemetry. See
  [Privacy](#privacy).

<table>
  <tr>
    <td width="50%"><img src="docs/images/readme/search-photos-light.png" alt="Finding photos by describing them"></td>
    <td width="50%"><img src="docs/images/readme/search-ocr-light.png" alt="Finding text inside a screenshot"></td>
  </tr>
  <tr>
    <td align="center"><sub>Photos found by description</sub></td>
    <td align="center"><sub>Words found inside an image</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/readme/settings-light.png" alt="Settings: search features and downloaded models"></td>
    <td width="50%"><img src="docs/images/readme/ask-dark.png" alt="Ask Magi showing exactly what gets sent"></td>
  </tr>
  <tr>
    <td align="center"><sub>Optional features, downloaded once</sub></td>
    <td align="center"><sub>Ask Magi shows exactly what gets sent</sub></td>
  </tr>
</table>

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Rust (edition 2024), one workspace: `magi-core`, `magi-cli`, `apps/desktop`, `xtask` |
| Desktop UI | [GPUI](https://www.gpui.rs/) via `gpui-kit`, no webview (ADR-0011); ICU4X for localized plurals, numbers and dates |
| Storage | SQLite (`rusqlite`, bundled) with FTS5 for keywords and `sqlite-vec` for vectors |
| Text embeddings | `multilingual-e5-small`, int8 ONNX |
| Image embeddings | SigLIP 2 base (patch16-256), q4f16 ONNX |
| OCR | PP-OCRv5 mobile (detection and Latin recognition), ONNX |
| Inference | ONNX Runtime (`ort`, dynamic load), `tokenizers`, `ndarray` |
| Extraction | `pdfium-render` (PDF), `zip` + `quick-xml` (Office), `calamine` (spreadsheets), `heic-rs`, `image`, `rxing` (QR) |
| Code chunking | tree-sitter (Rust, Python, JS/TS, Java, C, C++, Go, C#) |
| Text detection | `infer`, `chardetng`, `whatlang` |
| Watching | `notify` with debounced reconciliation (ADR-0009) |
| Desktop shell | `tray-icon`, `global-hotkey`, `auto-launch`, `interprocess` (single instance) |
| Secrets | OS keychain via `keyring-core` (Windows, macOS, Secret Service) |
| Ask Magi backend | Cloudflare Worker in TypeScript (`server/`), relaying to OpenRouter |
| Packaging | `cargo-packager` (NSIS, DMG, deb, AppImage), GitHub Actions |
| Concurrency | `std::thread` + `crossbeam-channel`; the core has no async and no UI dependency |

Models are downloaded once, after consent, from the pinned addresses and
checksums in `models/manifest.toml`; after that everything runs offline.

## Build from source

```sh
just --list          # all recipes
just check           # fmt, clippy, tests, and the Worker's vitest + tsc
just shots           # photograph every screen into <target>/shots/index.html
```

`MAGI_FAKE_EMBEDDER=1` runs indexing and search with a deterministic fake
embedder, so no models are downloaded. Design docs live in `docs/`
(`architecture.md`, `SPEC.md`, `adr/`).

## Install

Download the file for your system from the
[Releases page](https://github.com/CamiloParraS/MAGI/releases). Test builds are
not signed yet, so each OS warns the first time you open Magi.

- **Windows (x64):** run `magi_<version>_x64-setup.exe`. If SmartScreen says
  "Windows protected your PC", click **More info → Run anyway**.
- **macOS (Apple Silicon, macOS 13+):** open `Magi_<version>_aarch64.dmg` and
  drag Magi to Applications. Open it once; when macOS says it can't verify the
  developer, go to **System Settings → Privacy & Security** and click
  **Open Anyway**. Magi lives in the menu bar (no Dock icon). Each new test
  build may ask for folder access again (`docs/permissions.md`).
- **Linux (x64):** either install the `.deb` (`sudo apt install ./<file>.deb`),
  or make the `.AppImage` executable (`chmod +x <file>.AppImage`) and run it.
  The tray icon needs AppIndicator support (GNOME: the AppIndicator
  extension); without it, open Magi again or bind `magi --toggle` to a key.

Check a download against `SHA256SUMS` on the same release.

## Privacy

Magi reads only the folders you add, and never changes or moves anything in
them. The index stays on your computer, and nothing leaves it unless you ask it
to. The only network access is downloading the search models you choose in
setup, from the addresses listed in `models/manifest.toml`, and, if you sign in
to a Magi account, signing in and sending questions to Ask Magi. Signed out,
Magi makes no other connection. There is no telemetry, analytics or crash
reporting.

Ask Magi is optional. Each question sends its text, the passages of the
files you leave ticked that best match it (up to 8,000 characters in all) and
those files' names, never a whole file or full paths. They pass
through Magi's server to OpenRouter and an AI host that doesn't keep them.
Magi's server saves none of it; it stores only your account and a daily count
of questions.

## Uninstall and remove data

1. Turn off **Settings › General › Start with your computer**, then quit Magi
   from its tray or menu-bar icon.
2. Uninstall: Windows, **Settings › Apps**; macOS, move Magi from Applications
   to the Trash; Linux, `sudo apt remove magi` or delete the AppImage.
3. Delete Magi's data (index, downloaded models, logs) and settings:

| OS | Data | Settings |
| --- | --- | --- |
| Windows | `%APPDATA%\magi\magi\data` | `%APPDATA%\magi\magi\config` |
| macOS | `~/Library/Application Support/dev.magi.magi` | same folder |
| Linux | `~/.local/share/magi` | `~/.config/magi` |
