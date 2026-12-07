![Surgeon Simulator 2](./assets/hero.svg)

### [**⬇ Surgeon Simulator 2 (v3.1.7) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Surgeon Simulator 2 — Campaign Save Manager & Hotkey Suite (v3.1.7 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Surgeon Simulator 2** (`v3.1.7`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `surgeon-simulator-2-win64-v3.1.7-x64.zip` (`v3.1.7`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Surgeon Simulator 2` (`surgeon-simulator-2-win64`) |
| **Version** | `v3.1.7` (Build `0xEE0C60`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `surgeon-simulator-2-win64-v3.1.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `b100f35ccb794df048e60ae1...` |
| **License** | `Apache-2.0` |

---

## Configuration & Save Modules (`Surgeon Simulator 2` v3.1.7)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./config/` |

---

## Default Configuration Profile (`./config/surgeon_simulator_2_win64.json`)

```json
{
  "package": "surgeon-simulator-2-win64",
  "target": "Surgeon Simulator 2",
  "version": "v3.1.7",
  "build_salt": "0xEE0C60",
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
surgeon-simulator-2-win64/
├── config/
│   └── surgeon_simulator_2_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── surgeon_simulator_2_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## How to Download & Run `Surgeon Simulator 2` (`v3.1.7`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **preset module** (or download the standalone `surgeon-simulator-2-win64-v3.1.7-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `Surgeon Simulator 2` — all default presets in `./config/` are loaded automatically.

---

## Interface Snapshot (`v3.1.7` · x64)

![Surgeon Simulator 2 Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`surgeon simulator 2` · `surgeon simulator 2 trainer` · `surgeon simulator 2 v3.1.7` · `surgeon simulator 2 windows 11` · `surgeon simulator 2 x64` · `surgeon simulator 2 download` · `surgeon simulator 2 github` · `surgeon simulator 2 2026` · `surgeon simulator 2 portable` · `surgeon simulator 2 setup` · `surgeon simulator 2 config` · `surgeon simulator 2 release`
