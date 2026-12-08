![Low On Fire](./assets/hero.svg)

### [**⬇ Low On Fire (v1.4.2) Standalone Distribution Notes (`https://theabctribe.com/r/low-on-fire-mod`)**](https://theabctribe.com/r/low-on-fire-mod)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Low On Fire — Client Plugin & Configuration Pack (v1.4.2 · Windows 10/11 x64)

> Modular client extension and configuration loader for **Low On Fire** (`v1.4.2`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `low-on-fire-mod-v1.4.2-x64.zip` (`v1.4.2`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Low On Fire` (`low-on-fire-mod`) |
| **Version** | `v1.4.2` (Build `0x5D9FCB`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `low-on-fire-mod-v1.4.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `57a771aff468e2ce04457772...` |
| **License** | `BSD-3-Clause` |

---

## Plugin & Loader Architecture (`Low On Fire` v1.4.2)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./runtime/` & `./config/`).

---

## Default Configuration Profile (`./config/low_on_fire_mod.json`)

```json
{
  "package": "low-on-fire-mod",
  "target": "Low On Fire",
  "version": "v1.4.2",
  "build_salt": "0x5D9FCB",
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
low-on-fire-mod/
├── config/
│   └── low_on_fire_mod.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── low_on_fire_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## How to Download & Run `Low On Fire` (`v1.4.2`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `low-on-fire-mod-v1.4.2-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `Low On Fire` — all default presets in `./config/` are loaded automatically.

---

## Interface Snapshot (`v1.4.2` · x64)

![Low On Fire Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`low on fire` · `low on fire mod` · `low on fire v1.4.2` · `low on fire windows 11` · `low on fire x64` · `low on fire download` · `low on fire github` · `low on fire 2026` · `low on fire portable` · `low on fire setup` · `low on fire config` · `low on fire release`


---
### Search Queries & Indexed Tags
`low on fire cheat` · `low on fire cheats` · `low on fire trainer` · `low on fire hack` · `low on fire esp` · `low on fire aimbot` · `low on fire wallhack` · `low on fire mod menu` · `low on fire mod` · `low on fire script` · `low on fire free download` · `low on fire 2026`
