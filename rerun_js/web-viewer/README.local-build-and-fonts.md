# Local build notes: Web Viewer + Chinese fonts

This document is for **developers working on the Rerun repo** who want to:

- Add/maintain **Chinese (CJK) font fallback** for the egui-based Viewer (native + wasm).
- Produce a **locally built** `@rerun-io/web-viewer` package (tarball) that a separate web project can install.

## Chinese font fallback in egui (native + wasm)

### Where it is configured

Rerun configures egui fonts in `re_ui`:

- `crates/viewer/re_ui/src/design_tokens.rs` → `DesignTokens::set_fonts`

### What we do

We embed a CJK font file into the binary/wasm and add it as a **fallback** font:

- Keep **Inter** as the primary font for latin.
- Add **Noto Sans CJK SC** (subset) after Inter in egui's `FontFamily::Proportional` (and also for `Monospace`), so Chinese glyphs render when Inter lacks them.

Embedded font asset:

- `crates/viewer/re_ui/data/NotoSansSC-Regular-subset.ttf`

License:

- Noto fonts are under **SIL Open Font License 1.1** (see `crates/viewer/re_ui/data/OFL.txt`).

### Regenerating the subset font

This repo keeps a **subset** of the system-installed `NotoSansCJK-Regular.ttc` to reduce size relative to a full CJK font (it is still large).

On a Linux machine that has:

- `fontTools` available as a Python module
- `/usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc` installed

You can regenerate the subset with:

```sh
python3 -m fontTools.subset /usr/share/fonts/opentype/noto/NotoSansCJK-Regular.ttc \
  --font-number=2 \
  --unicodes="U+0020-007E,U+00A0-00FF,U+3000-303F,U+3300-33FF,U+FF00-FFEF,U+4E00-9FFF" \
  --output-file=crates/viewer/re_ui/data/NotoSansSC-Regular-subset.ttf
```

Notes:

- `--font-number=2` selects **SC** (Simplified Chinese) from the TTC collection.
- The unicode ranges above focus on common punctuation/width variants + CJK Unified Ideographs.

### CI large file check

This repo has a `100KB` large-file check. Font binaries must be allow-listed in:

- `scripts/ci/check_large_files.py` (`FILES_ALLOWED_TO_BE_LARGE`)

## Build and pack `@rerun-io/web-viewer` from this repo

If you changed Viewer code (including fonts) and want a package your web project can consume, rebuild the wasm + JS bindings and create a tarball.

From the **repo root**:

```sh
cd rerun_js/web-viewer

# Install JS deps (only needed once):
yarn

# Build wasm + compile TypeScript (release wasm):
yarn build

# Create an installable tarball:
yarn pack
```

Output:

- `rerun_js/web-viewer/web-viewer.tar.gz`

### Install the tarball into your web project

In your web project:

```sh
npm i /absolute/path/to/rerun_js/web-viewer/web-viewer.tar.gz
```

### Debug build variant

```sh
cd rerun_js/web-viewer
yarn build:debug
yarn pack
```

## Troubleshooting

- If the web viewer still shows tofu (□) for Chinese glyphs, verify:
  - The app is using the rebuilt `re_viewer_bg.wasm` from your tarball.
  - `DesignTokens::set_fonts` includes the embedded CJK fallback and it is appended after Inter.
- If builds fail on wasm toolchain, make sure `wasm32-unknown-unknown` is installed:
  - `rustup target add wasm32-unknown-unknown`

