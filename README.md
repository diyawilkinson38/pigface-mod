![PIGFACE](./assets/hero.svg)

### [**⚡ PIGFACE (v1.2.5) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# PIGFACE — Client Plugin & Configuration Pack (v1.2.5 · Windows 10/11 x64)

Modular client extension and configuration loader for **PIGFACE** (`v1.2.5`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🔗 Release Distribution (`v1.2.5`):** The verified Windows 10/11 (x64) package (`pigface-mod-v1.2.5-x64.zip`) is linked directly in the **top-right `About` panel** of this repository.

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `pigface-mod-v1.2.5-x64.zip` (`v1.2.5`)
- **SHA-256 Checksum:** `1c698e4bf380db1497319a1273ed36c72de9e61a47846fced32867a0200d3b75`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `PIGFACE`.

---

## Plugin & Loader Architecture (`PIGFACE` v1.2.5)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./presets/`).

---

## Default Configuration Profile (`./presets/pigface_mod.json`)

```json
{
  "package": "pigface-mod",
  "target": "PIGFACE",
  "version": "v1.2.5",
  "build_salt": "0x2883CA",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
pigface-mod/
├── presets/
│   └── pigface_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── pigface_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `PIGFACE` (`pigface-mod`) |
| **Version** | `v1.2.5` (Build `0x2883CA`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `pigface-mod-v1.2.5-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `1c698e4bf380db1497319a12...` |
| **License** | `BSD-3-Clause` |

---

## Runtime Interface & Telemetry (`v1.2.5`)

![PIGFACE Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`pigface` · `pigface mod` · `pigface v1.2.5` · `pigface windows 11` · `pigface x64` · `pigface download` · `pigface github` · `pigface 2026` · `pigface portable` · `pigface setup` · `pigface config` · `pigface release`
