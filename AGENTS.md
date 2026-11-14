# AeroOS — OpenCode Agent Guide (Token-Minimal Rules)

## Token Budget Rules (CRITICAL)
1. **Never read entire large files**: Use `git grep -n` first, then read only the 30–50 relevant lines (`src/aero-hub/main.rs`, `src/aero-webapp/main.rs`, `docs/styles.css`, `docs/hub/hub.css`).
2. **Never read binary/image assets**: Ignore `configs/wallpapers/`, `docs/assets/wallpapers/`, and `*.iso`.
3. **Quiet verification only**: Validate changes with single-line quiet checks instead of verbose builds.
4. **No Python / No Go**: AeroOS native tools use **Rust** (`rustc -O`, zero Cargo crates) and **C++17** (`g++` + Qt5 WebEngine).

## Repository Map
- `aero-setup.sh` — Ubuntu 26.04 LTS (`resolute`) Sway Wayland bootstrap & chroot setup script.
- `build-iso.sh` / `build-iso-wsl1.sh` — Live ISO builders using `unsquashfs` + `xorriso -boot_image any replay`.
- `aero-theme` / `aero-power` — POSIX/Bash desktop utilities for live theme switching and session control.
- `src/aero-hub/main.rs` — Pure `std` Rust HTTP + `/proc` telemetry server for the Control Hub (`Makefile` target: `make hub`).
- `src/aero-webapp/main.rs` — Pure `std` Rust CLI for borderless WebApps & `.desktop` generation (`Makefile` target: `make webapp`).
- `src/aero-browser/main.cpp` — C++17 + Qt5 WebEngine browser with `--app <url>` frameless mode (`Makefile` target: `make browser`).
- `configs/` — Sway, Waybar, Kitty, Mako, Wofi, Swaylock, sysctl, and 4 themes (`aero`, `nordic`, `sonokai`, `nostalgia9x`).
- `docs/` — GitHub Pages showcase (`docs/index.html`, `docs/styles.css`, `docs/app.js`) and Control Hub UI (`docs/hub/`).

## Fast Verification Commands
```bash
bash -n aero-setup.sh build-iso.sh build-iso-wsl1.sh aero-theme aero-power
shellcheck -S warning aero-setup.sh build-iso.sh build-iso-wsl1.sh aero-theme aero-power
make hub webapp && make clean
jq empty configs/waybar/config configs/themes/*/theme.json
node -e 'new Function(require("fs").readFileSync("docs/app.js","utf8"))'
```
