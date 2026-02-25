# AntiFriz Roleplay Stuff

A Foundry VTT module that enhances roleplay immersion — character music, portrait galleries, and weapon/defensive visual effects.

**Foundry VTT v13** | **Svelte 4** | **TRL (TyphonJS Runtime Library)**

---

## Module Subsystems

### 🎵 [Character Music](Character-Music)

Per-actor and per-item music player with playlists, categories, and GM broadcast.

- Multiple tracks per character/item with customizable categories
- Built-in player with play/pause/stop/seek controls
- **GM Broadcast** — stream music to specific players or all clients
- **Permission system** — per-track visibility (Everyone, Owner, GM Only, Custom)
- Real-time socket synchronization

**Access:** 🎵 button on Actor/Item sheet headers.

---

### 🖼️ [Portrait Gallery](Portrait-Gallery)

Visual galleries for character portraits and token images.

- Separate **Portraits** and **Tokens** tabs (Actors only)
- One-click image switch for portraits and tokens
- **Permission system** — per-image visibility control
- Image search, filtering, and full-size popout
- Drag & drop reordering

**Access:** 🖼️ button on Actor/Item sheet headers.

---

### 💥 [Weapon FX](Weapon-FX-Overview)

Sound and visual effects when weapons are used — gunshots, projectile animations, muzzle flashes, impacts.

- **Multiple sounds per item** with random/sequential/all playback modes
- **Projectile animations** (source → target) with hit/miss/stray handling
- **Muzzle flash** and **impact** effects at source/target tokens
- **Rate of fire** — single, semi, burst, full-auto with per-shot FX
- **Shot events** — hit, miss, jam (malfunction), stray (collateral)
- **Sequencer integration** — high-quality animations when [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer) is installed
- **Builtin fallback** — basic PIXI effects + HTML Audio when Sequencer is not available
- **[Provider API](Weapon-FX-Provider-Guide)** for game system integration

**Access:** 💥 button on Item sheet headers (requires GM to enable "Weapon FX" in module settings).

---

### 🛡️ [Defensive FX](Defensive-FX-Overview)

Reactive effects on the defender's token — shield hits, armor deflections, force field auras.

- **Shield hit** — directional flash when a shield absorbs damage
- **Armor deflect / penetrate** — sparks on deflection, blood/damage on penetration
- **Shield aura lifecycle** — intro → persistent loop → outro (or overload explosion)
- **Aura modes** — permanent, round-based, reactive (flash-on-hit only)
- **[Provider API](Weapon-FX-Provider-Guide#8-defensive-fx)** — convenience methods for system integration

**Access:** 🛡️ button on Item sheet headers (requires GM to enable "Weapon FX" in module settings).

---

## For System/Module Developers

If you develop a game system or module and want your attacks to automatically trigger Weapon FX effects:

👉 **[Weapon FX Provider Guide](Weapon-FX-Provider-Guide)** — full integration guide with examples for DnD 5e, PF2e, Dark Heresy 2e, and custom systems.

Key topics:
- [Quick Start](Weapon-FX-Provider-Guide#2-quick-start) — register a provider in < 20 lines
- [Shot Events](Weapon-FX-Provider-Guide#shot-events-hit--miss--jam--stray) — hit/miss/jam/stray per-shot data
- [Defensive FX](Weapon-FX-Provider-Guide#8-defensive-fx) — shield/armor reactive effects
- [Macro Integration](Weapon-FX-Provider-Guide#9-macro-based-integration) — use the API from macros without a provider
- [API Reference](Weapon-FX-Provider-Guide#10-api-reference) — complete method signatures

---

## Installation

~~### Via Manifest URL~~

~~1. In Foundry VTT → **Add-on Modules** → **Install Module**~~
~~2. Paste:~~
~~   ```~~
~~   https://github.com/Anti-Friz/antifriz-roleplay-stuff/releases/latest/download/module.json~~
~~   ```~~
~~3. Click **Install**~~

### Manual

1. Download from [GitHub Releases](https://github.com/Anti-Friz/antifriz-roleplay-stuff/releases)
2. Extract to `Data/modules/`
3. Enable in **Manage Modules**

---

## Settings

| Setting | Scope | Description |
|---------|-------|-------------|
| **Enable Weapon FX** | World (GM) | Master switch for the entire Weapon FX + Defensive FX subsystem |
| **Music Categories** | World (GM) | Customize music categories (Theme, Combat, Ambient, etc.) |
| **Show Music Button** | Client | Toggle music button on Actor/Item sheets |
| **Show Gallery Button** | Client | Toggle gallery button on Actor/Item sheets |
| **Debug Mode** | Client | Enable `[ARS]` console logging |

---

## Links

- [GitHub Repository](https://github.com/Anti-Friz/antifriz-roleplay-stuff)
- [Latest Release](https://github.com/Anti-Friz/antifriz-roleplay-stuff/releases/latest)
- [Issue Tracker](https://github.com/Anti-Friz/antifriz-roleplay-stuff/issues)
