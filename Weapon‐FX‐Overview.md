# Weapon FX Overview

> 🏠 [Back to Home](Home) | 📖 [Provider Guide](Weapon-FX-Provider-Guide) | 🛡️ [Defensive FX](Defensive-FX-Overview)

---

## What is Weapon FX?

Weapon FX adds **sound and visual effects** when items (weapons, spells, etc.) are used in Foundry VTT. Effects are configured per-item and triggered by a [Provider](Weapon-FX-Provider-Guide) or via macros.

---

## Features

### 🔊 Sound Effects
- **Multiple sounds per item** — add several gunshot/spell variants
- **Playback modes** — Random (weighted), Sequential, or All simultaneously
- **Per-shot variety** — each shot in a burst can pick a different sound
- **Volume control** per sound

### 🎯 Projectile Animations
- Source token → target token trajectory
- **Hit** — projectile arrives at target with impact effect
- **Miss** — projectile offset using Sequencer's `.missed()` API
- **Stray** — projectile redirected to an unintended target (collateral)
- **Travel modes** — beam (laser), projectile (bullet/arrow), pulse (blaster bolt)

### 💥 Muzzle Flash & Impact
- **Muzzle flash** at the source token (front edge, facing target)
- **Impact effect** at the target token (hit/stray only, not on miss)
- Configurable scale, color, and Sequencer DB paths

### 🔫 Rate of Fire
- **Single** — one shot per use
- **Semi-auto** — one shot (flavor distinction from single)
- **Burst** — configurable shot count (default 3)
- **Full-auto** — configurable shot count (default 5)
- Configurable delay between shots with optional ±30% randomization

### 💫 Shot Events
Providers can send per-shot outcomes:

| Event | Sound | Muzzle | Projectile | Impact | Description |
|-------|-------|--------|-----------|--------|-------------|
| `hit` | ✅ | ✅ | ✅ at target | ✅ | Shot hits intended target |
| `miss` | ✅ | ✅ | ✅ offset | ❌ | Shot misses |
| `jam` | 🔧 | ❌ | ❌ | ❌ | Weapon malfunction |
| `stray` | ✅ | ✅ | ✅ at bystander | ✅ | Missed original, hit another |

---

## How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌────────────────────┐
│  Provider        │     │  WeaponFxService  │     │  Renderer          │
│  (system hook    │────►│  (orchestration)  │────►│  Sequencer or      │
│   or macro)      │     │                  │     │  Builtin (PIXI)    │
└─────────────────┘     └──────────────────┘     └────────────────────┘
                              │
                              ▼
                        ┌──────────────┐
                        │ Item Flags   │
                        │ (FX config)  │
                        └──────────────┘
```

1. **Provider** detects an attack/spell use and calls `api.playWeaponFx(item)`
2. **WeaponFxService** reads FX config from item flags, resolves targets, picks sounds
3. **Renderer** plays the effects — Sequencer (if available) or builtin PIXI fallback
4. **Socket** broadcasts to all clients (Sequencer handles its own sync; builtin uses module sockets)

---

## Sequencer vs Builtin

| Feature | Sequencer | Builtin (no Sequencer) |
|---------|-----------|------------------------|
| **Sound** | Positional via `.sound().atLocation()` | HTML `Audio` API |
| **Projectile** | `.stretchTo()` with `.webm` assets | PIXI line/dot animation |
| **Muzzle/Impact** | `.effect()` with JB2A assets | PIXI circle flash |
| **Miss handling** | `.missed()` automatic offset | Manual coordinate offset |
| **Sync** | Native (all clients see effects) | Module socket broadcast |
| **Quality** | ⭐⭐⭐⭐⭐ | ⭐⭐ (functional but basic) |

> **Recommendation:** Install [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer) + [JB2A](https://github.com/Jules-Bens-Aa/JB2A_DnD5e) for the best visual experience. The module works without them, but effects are limited to basic lines and circles.

---

## Configuration (UI)

Access via the 💥 button on any Item sheet header (requires "Enable Weapon FX" in module settings).

### Sections

| Section | Description |
|---------|-------------|
| **Enable FX** | Master toggle for this item |
| **Effect Type** | Ranged / Melee / Magic / Thrown / Custom |
| **Rate of Fire** | Single / Semi / Burst / Auto + delay settings |
| **Sounds** | Sound list with add/remove, volume, weight, playback mode |
| **Projectile** | Sequencer DB path / custom .webm / builtin type + travel mode |
| **Muzzle Flash** | Effect at source token |
| **Impact Effect** | Effect at target token |

### Import / Export

FX configurations can be exported to JSON and imported onto other items — useful for sharing setups across weapons of the same type.

---

## Integration

### For System Developers

Register a [Provider](Weapon-FX-Provider-Guide) to trigger FX from your system's attack hooks:

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'my-system',
      label: 'My System',
      systemId: 'my-system-id',
      init() {
         this._hookId = Hooks.on('my-system.attack', (item) => {
            api.playWeaponFx(item);
         });
      },
      destroy() {
         if (this._hookId) Hooks.off('my-system.attack', this._hookId);
      }
   });
});
```

### For Users (Macros)

No provider needed — trigger FX directly:

```javascript
const api = game.modules.get('antifriz-roleplay-stuff')?.api;
const weapon = canvas.tokens.controlled[0]?.actor.items.getName('Bolt Pistol');
if (weapon) await api.playWeaponFx(weapon);
```

---

## See Also

- [Weapon FX Provider Guide](Weapon-FX-Provider-Guide) — full integration guide
- [Defensive FX Overview](Defensive-FX-Overview) — shield/armor reactive effects
- [Home](Home) — module overview
