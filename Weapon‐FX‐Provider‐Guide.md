# Weapon FX Provider Guide

> Guide for game system and module developers who want to integrate with the AntiFriz Roleplay Stuff **Weapon FX** subsystem.
>
> 🏠 [Back to Home](Home) | 💥 [Weapon FX Overview](Weapon-FX-Overview) | 🛡️ [Defensive FX Overview](Defensive-FX-Overview)

---

## Table of Contents

1. [What is a Provider?](#1-what-is-a-provider)
2. [Quick Start](#2-quick-start)
3. [Provider Interface](#3-provider-interface)
4. [Registration Timing](#4-registration-timing)
5. [Target Resolution](#5-target-resolution)
6. [Examples by System Type](#6-examples-by-system-type)
7. [Rate of Fire & Effect Chain](#7-rate-of-fire--effect-chain)
8. [Defensive FX](#8-defensive-fx)
9. [Macro-based Integration](#9-macro-based-integration)
10. [API Reference](#10-api-reference)
11. [Troubleshooting](#11-troubleshooting)
12. [Best Practices](#12-best-practices)

---

## 1. What is a Provider?

A **Provider** is a small integration layer that tells the Weapon FX system **when** to play effects. Every game system handles attacks, spell casting, and item usage differently — providers bridge that gap.

```
Your System                    AntiFriz Weapon FX
┌──────────────┐              ┌──────────────────┐
│              │   provider   │                  │
│ Attack Roll  ├─────────────►│ Play FX          │
│ Spell Cast   │   triggers   │ (sound +         │
│ Item Use     │              │  animation)      │
│              │              │                  │
└──────────────┘              └──────────────────┘
```

Without a provider, **no FX will be triggered automatically**. Providers are the sole integration point — there is no built-in chat message parsing or guessing. A dedicated provider ensures FX triggers at exactly the right moment in your system's workflow.

---

## 2. Quick Start

### Minimal Provider (< 20 lines)

```javascript
// In your system module's main script
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   
   api.registerFxProvider({
      id: 'my-system',
      label: 'My System Weapon FX',
      systemId: 'my-system-id',  // Must match game.system.id
      
      init() {
         // Replace 'my-system.attackRoll' with YOUR system's hook
         this._hookId = Hooks.on('my-system.attackRoll', (actor, item, rollData) => {
            api.playWeaponFx(item);
         });
      },
      
      destroy() {
         if (this._hookId) {
            Hooks.off('my-system.attackRoll', this._hookId);
         }
      }
   });
});
```

That's it! When your system fires the `my-system.attackRoll` hook, Weapon FX will:
1. Check if the subsystem is enabled (GM world setting)
2. Check if the item has FX configured
3. Pick a random sound (per shot if burst/auto fire)
4. Resolve source token and targets
5. Play the effect on the canvas for all clients

> **Tip:** For richer FX, pass `shotEvents` to differentiate hits, misses, and jams. See [Shot Events](#shot-events-hit--miss--jam--stray) for details.

---

## 3. Provider Interface

```typescript
interface FxTriggerProvider {
   /** Unique identifier for this provider */
   id: string;
   
   /** Human-readable name (shown in settings/debug) */
   label: string;
   
   /** 
    * Target game system ID, or '*' for all systems.
    * Provider will only be active when game.system.id matches.
    */
   systemId: string;
   
   /** 
    * Called once when the provider is registered and the system matches.
    * Use this to set up Hooks.on() listeners.
    * `this` refers to the provider object.
    */
   init(): void;
   
   /** 
    * Called when provider is unregistered or module is disabled.
    * Must clean up all hooks and listeners.
    */
   destroy(): void;
   
   /**
    * Optional: Custom target resolution.
    * Return target tokens from your system's targeting data.
    * Return null/undefined to fall back to standard resolution.
    * 
    * @param item - The item being used
    * @param context - System-specific context you pass to playWeaponFx
    * @returns Token[] | null
    */
   getTargets?(item: Item, context: any): Token[] | null;
}
```

---

## 4. Registration Timing

### When does the hook fire?

```
Foundry Init
    │
    ├── Hooks.once('init')          ← Settings registered
    │
    ├── Hooks.once('ready')         ← Module initializes API
    │       │
    │       └── Hooks.callAll('antifriz-roleplay-stuff.registerProviders', api)
    │                                    ↑
    │                         YOUR PROVIDER REGISTERS HERE
    │
    └── Game is ready
```

### Safe Registration Pattern

```javascript
// Option A: Listen for the hook (recommended)
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({ ... });
});

// Option B: Late registration (if your module loads after)
Hooks.once('ready', () => {
   const arsModule = game.modules.get('antifriz-roleplay-stuff');
   if (!arsModule?.active) return;
   
   const api = arsModule.api;
   if (api) {
      api.registerFxProvider({ ... });
   }
});
```

### Multiple Providers

You can register multiple providers — e.g., separate providers for weapon attacks and spell casting:

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'my-system-weapons',
      label: 'My System — Weapon Attacks',
      systemId: 'my-system',
      init() { /* listen to weapon hooks */ },
      destroy() { /* cleanup */ }
   });
   
   api.registerFxProvider({
      id: 'my-system-spells',
      label: 'My System — Spell Casting',
      systemId: 'my-system',
      init() { /* listen to spell hooks */ },
      destroy() { /* cleanup */ }
   });
});
```

---

## 5. Target Resolution

### Default Behavior (no custom targets)

When you call `api.playWeaponFx(item)` without specifying targets:

1. **`game.user.targets`** — Standard Foundry targeting
2. **No targets** — Only source effects play (muzzle flash + sound, no projectile)

### Passing Explicit Targets

```javascript
const targetToken = canvas.tokens.get(mySystemTargetTokenId);
api.playWeaponFx(item, { targets: [targetToken] });
```

### Custom Target Resolution via Provider

```javascript
api.registerFxProvider({
   id: 'my-system',
   label: 'My System',
   systemId: 'my-system',
   
   init() {
      this._hookId = Hooks.on('my-system.attack', (attackData) => {
         api.playWeaponFx(attackData.item, {
            systemContext: attackData
         });
      });
   },
   
   getTargets(item, systemContext) {
      if (!systemContext?.targetActorId) return null;  // null = use default
      const token = canvas.tokens.placeables.find(
         t => t.actor?.id === systemContext.targetActorId
      );
      return token ? [token] : [];
   },
   
   destroy() {
      if (this._hookId) Hooks.off('my-system.attack', this._hookId);
   }
});
```

### Source Token Resolution

Automatically resolved from:
1. Currently controlled token on canvas
2. Token matching the item's parent actor
3. Explicitly passed: `api.playWeaponFx(item, { sourceToken: myToken })`

---

## 6. Examples by System Type

### DnD 5e

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'dnd5e-weapon-fx',
      label: 'D&D 5e Weapon FX',
      systemId: 'dnd5e',
      
      init() {
         this._hookId = Hooks.on('dnd5e.useItem', (item, config, options) => {
            if (!item.hasAttack) return;
            api.playWeaponFx(item);
         });
      },
      
      destroy() {
         if (this._hookId) Hooks.off('dnd5e.useItem', this._hookId);
      }
   });
});
```

### Pathfinder 2e

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'pf2e-weapon-fx',
      label: 'Pathfinder 2e Weapon FX',
      systemId: 'pf2e',
      
      init() {
         this._hookId = Hooks.on('pf2e.startCheck', (actor, check, context) => {
            if (check.type !== 'attack-roll') return;
            const item = context?.item;
            if (item) api.playWeaponFx(item);
         });
      },
      
      destroy() {
         if (this._hookId) Hooks.off('pf2e.startCheck', this._hookId);
      }
   });
});
```

### Dark Heresy 2e (Custom Targeting + Shot Events)

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'dh2e-weapon-fx',
      label: 'Dark Heresy 2e Weapon FX',
      systemId: 'dark-heresy-2nd',

      init() {
         this._hookId = Hooks.on('dh2e.weaponFired', (attackResult) => {
            const { weapon, shooterActorId, shotResults, jammed } = attackResult;

            const sourceToken = canvas.tokens.placeables.find(
               t => t.actor?.id === shooterActorId
            );

            const shotEvents = [];

            if (jammed) {
               shotEvents.push({ type: 'jam' });
            } else {
               for (const shot of shotResults) {
                  const targetToken = canvas.tokens.placeables.find(
                     t => t.actor?.id === shot.targetActorId
                  );

                  if (shot.hit) {
                     shotEvents.push({ type: 'hit', target: targetToken });
                  } else if (shot.strayTargetActorId) {
                     const strayToken = canvas.tokens.placeables.find(
                        t => t.actor?.id === shot.strayTargetActorId
                     );
                     shotEvents.push({
                        type: 'stray',
                        target: targetToken,
                        strayTarget: strayToken
                     });
                  } else {
                     shotEvents.push({ type: 'miss', target: targetToken });
                  }
               }
            }

            api.playWeaponFx(weapon, { sourceToken, shotEvents });
         });
      },

      destroy() {
         if (this._hookId) Hooks.off('dh2e.weaponFired', this._hookId);
      }
   });
});
```

---

### Shot Events (Hit / Miss / Jam / Stray)

Providers can pass **per-shot event data** to control exactly what happens for each shot:

```javascript
api.playWeaponFx(weapon, {
   shotEvents: [
      { type: 'hit', target: targetToken },
      { type: 'miss', target: targetToken },
      { type: 'stray', target: targetToken, strayTarget: bystanderToken },
      { type: 'jam' }
   ]
});
```

#### Shot Event Types

| Event | Sound | Muzzle Flash | Projectile | Impact | Description |
|-------|-------|-------------|-----------|--------|-------------|
| `hit` | ✅ | ✅ | ✅ at target | ✅ at target | Shot hits intended target |
| `miss` | ✅ | ✅ | ✅ offset (`.missed()`) | ❌ | Shot fires but misses |
| `jam` | 🔧 jam sound | ❌ | ❌ | ❌ | Weapon malfunction |
| `stray` | ✅ | ✅ | ✅ at strayTarget | ✅ at strayTarget | Missed original, hit bystander |

#### Full ShotEvent Shape

```typescript
interface ShotEvent {
   type: 'hit' | 'miss' | 'jam' | 'stray';
   target?: Token;          // Who was aimed at
   strayTarget?: Token;     // Bystander hit (stray only)
   delay?: number;          // Override delay before this shot (ms)
   catastrophic?: boolean;  // Jam only: weapon explodes
}
```

#### Jam & Catastrophic Jam

| | Normal Jam | Catastrophic Jam |
|---|-----------|-----------------|
| **Sound** | Jam sound (click/clang) | Explosion sound |
| **Visual** | Nothing | Explosion at source token |
| **When** | Minor malfunction | Critical failure, weapon destroyed |

```javascript
// Normal jam
shotEvents.push({ type: 'jam' });

// Catastrophic jam — weapon explodes
shotEvents.push({ type: 'jam', catastrophic: true });
```

#### Per-Shot Delay

Each shot event can override the delay before it plays:

```javascript
await api.playWeaponFx(weapon, {
   shotEvents: [
      { type: 'hit', target },                // Fires immediately
      { type: 'hit', target, delay: 80 },     // 80ms after first
      { type: 'hit', target, delay: 80 },     // 80ms after second
      { type: 'miss', target, delay: 200 },   // 200ms pause (recoil)
      { type: 'hit', target, delay: 80 },     // Back to burst
   ]
});
```

#### Mixed Jam + Shots

```javascript
// 3-round burst: 2 shots fire, then weapon jams
await api.playWeaponFx(weapon, {
   shotEvents: [
      { type: 'hit', target },
      { type: 'miss', target },
      { type: 'jam' }   // Jam on 3rd shot — remaining burst lost
   ]
});
```

#### Simple Mode (no shot events)

If your provider doesn't pass `shotEvents`, the system uses the item's Rate of Fire config and treats all shots as hits:

```javascript
api.playWeaponFx(weapon);
api.playWeaponFx(weapon, { targets: [targetToken] });
```

---

## 7. Rate of Fire & Effect Chain

### Rate of Fire Modes

When the provider doesn't supply `shotEvents`:

| Mode | Shot Count | Use case |
|------|-----------|----------|
| `single` | 1 | Bolt pistol, lasgun, bow |
| `semi` | 1 | Semi-auto (flavor distinction) |
| `burst` | `burstCount` (default 3) | Burst fire (bolter, SMG) |
| `auto` | `autoCount` (default 5) | Full-auto sustained fire |

When `shotEvents` **are** provided, rate of fire is ignored — the provider controls shot count.

### Effect Chain (per shot)

```
[delay] → [sound] → [muzzle flash] → [projectile → impact] → [casing]
               ↑              ↑                ↑                  ↑
          at source      front edge      source → target    ejected from source
```

### Sound Modes

| Mode | Behavior |
|------|----------|
| `random` | Pick one sound randomly (weighted) per shot |
| `sequential` | Cycle through sounds in order |
| `all` | Play all sounds simultaneously per shot |

> **For providers:** You don't need to care about effect chain details — they're configured by the user in the UI. Just call `playWeaponFx(item)` and the system handles everything.

---

## 8. Defensive FX

Defensive FX plays effects on the **defender's** token. See also: [Defensive FX Overview](Defensive-FX-Overview).

### Quick Start

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'my-system-defense',
      label: 'My System Defensive FX',
      systemId: 'my-system',

      init() {
         this._hookId = Hooks.on('my-system.damageApplied', (result) => {
            const { defenderToken, attackerToken, armorItem, shieldItem } = result;

            if (shieldItem && result.shieldAbsorbed > 0) {
               api.shieldHit(shieldItem, defenderToken, attackerToken);
            }

            if (armorItem && result.armorSaved) {
               api.armorDeflect(armorItem, defenderToken, attackerToken);
            }

            if (armorItem && !result.armorSaved) {
               api.armorPenetrate(armorItem, defenderToken, attackerToken);
            }
         });
      },

      destroy() {
         if (this._hookId) Hooks.off('my-system.damageApplied', this._hookId);
      }
   });
});
```

### Convenience Methods

| Method | When to call | Visual |
|--------|-------------|--------|
| `api.shieldHit(item, token, attacker?)` | Shield absorbs damage | Directional shield flash |
| `api.armorDeflect(item, token, attacker?)` | Armor save succeeds | Sparks / ricochet |
| `api.armorPenetrate(item, token, attacker?)` | Armor save fails | Blood / damage effect |
| `api.auraActivate(item, token)` | Shield turns on | Intro → persistent loop |
| `api.auraDeactivate(item, token)` | Shield turns off | Loop end → outro |
| `api.shieldOverload(item, token)` | Shield collapses | Explosion / shatter |

### Shield Aura Lifecycle

```
auraActivate           → auraDeactivate
     │                        │
     ▼                        ▼
 [intro effect]          [end loop]
     │                        │
     ▼                        ▼
 [persistent loop] ──── [outro effect]

                   OR

auraActivate           → shieldOverload
     │                        │
     ▼                        ▼
 [intro effect]          [end loop]
     │                        │
     ▼                        ▼
 [persistent loop] ──── [overload explosion]
```

### Aura Modes

| Mode | Behavior | Use case |
|------|----------|----------|
| `permanent` | Stays until `auraDeactivate` / `shieldOverload` | Energy shields, force fields |
| `rounds` | Provider calls `auraDeactivate` after N rounds | Timed buffs |
| `reactive` | No persistent visual — brief flash on `shieldHit` | Reactive armor |

### Activation Logic

The FX subsystem **never** decides whether a shield activates — your system decides. Call the FX method only if it happened:

```javascript
if (shieldActivated) {
   api.shieldHit(shieldItem, defenderToken, attackerToken);
}
// If shield didn't activate — don't call anything
```

---

## 9. Macro-based Integration

No provider needed — call the API directly:

### Simple Attack

```javascript
const api = game.modules.get('antifriz-roleplay-stuff')?.api;
if (!api) return ui.notifications.error('AntiFriz Roleplay Stuff not installed');

const token = canvas.tokens.controlled[0];
if (!token) return ui.notifications.warn('Select a token');

const weapon = token.actor.items.getName('Bolt Pistol');
if (!weapon) return ui.notifications.warn('Weapon not found');

await api.playWeaponFx(weapon);
```

### Sound Only

```javascript
const api = game.modules.get('antifriz-roleplay-stuff')?.api;
const weapon = canvas.tokens.controlled[0]?.actor.items.getName('Chainsword');
if (weapon) await api.playWeaponFx(weapon, { soundOnly: true });
```

### Burst Fire with Hit/Miss

```javascript
const api = game.modules.get('antifriz-roleplay-stuff')?.api;
const weapon = canvas.tokens.controlled[0]?.actor.items.getName('Heavy Bolter');
const target = Array.from(game.user.targets)[0];

if (weapon && target) {
   await api.playWeaponFx(weapon, {
      shotEvents: [
         { type: 'hit', target },
         { type: 'hit', target },
         { type: 'miss', target },
         { type: 'hit', target },
         { type: 'miss', target }
      ]
   });
}
```

### Defensive FX Macros

```javascript
const api = game.modules.get('antifriz-roleplay-stuff')?.api;
const token = canvas.tokens.controlled[0];
const attacker = Array.from(game.user.targets)[0];

// Shield hit
const shield = token.actor.items.getName('Refractor Field');
if (shield) await api.shieldHit(shield, token, attacker);

// Force field lifecycle
const forceField = token.actor.items.getName('Rosarius');
if (forceField) {
   await api.auraActivate(forceField, token);     // Turn on
   // ... later ...
   await api.auraDeactivate(forceField, token);    // Turn off
}
```

---

## 10. API Reference

### `api.playWeaponFx(item, options?)`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `item` | `Item` | Yes | Foundry Item with FX configured |
| `options.sourceToken` | `Token` | No | Override source token |
| `options.targets` | `Token[]` | No | Override targets. Ignored when `shotEvents` is provided. |
| `options.shotEvents` | `ShotEvent[]` | No | Per-shot event data |
| `options.soundOnly` | `boolean` | No | Sound only, skip visuals |
| `options.systemContext` | `any` | No | Passed to provider's `getTargets()` |

**Returns:** `Promise<void>`

### `api.playDefensiveFx(item, event)`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `item` | `Item` | Yes | Defensive item |
| `event.type` | `string` | Yes | `'shieldHit'` \| `'armorDeflect'` \| `'armorPenetrate'` \| `'auraActivate'` \| `'auraDeactivate'` \| `'shieldOverload'` |
| `event.token` | `Token` | Yes | Defending token |
| `event.attacker` | `Token` | No | For directional effects |

**Returns:** `Promise<void>`

### Convenience Methods

| Method | Equivalent |
|--------|-----------|
| `api.shieldHit(item, token, attacker?)` | `playDefensiveFx(item, { type: 'shieldHit', token, attacker })` |
| `api.armorDeflect(item, token, attacker?)` | `playDefensiveFx(item, { type: 'armorDeflect', token, attacker })` |
| `api.armorPenetrate(item, token, attacker?)` | `playDefensiveFx(item, { type: 'armorPenetrate', token, attacker })` |
| `api.auraActivate(item, token)` | `playDefensiveFx(item, { type: 'auraActivate', token })` |
| `api.auraDeactivate(item, token)` | `playDefensiveFx(item, { type: 'auraDeactivate', token })` |
| `api.shieldOverload(item, token)` | `playDefensiveFx(item, { type: 'shieldOverload', token })` |

### `api.registerFxProvider(provider)` / `api.unregisterFxProvider(id)`

Register/remove a trigger provider. See [Provider Interface](#3-provider-interface).

### `api.isSequencerAvailable()`

Returns `true` if [Sequencer](https://github.com/fantasycalendar/FoundryVTT-Sequencer) is installed and active.

### `api.getWeaponFxConfig(item)` / `api.getDefensiveFxConfig(item)`

Returns the merged config object from item flags, or `null` if not configured.

---

## 11. Troubleshooting

| Problem | Solution |
|---------|----------|
| **FX doesn't play** | Check: Module Settings → "Enable Weapon FX" is ON (GM only) |
| | Check: Item → 💥 Weapon FX → "Enable FX" is on |
| | Check: at least one sound is configured |
| | Enable Debug Mode → check console for `[ARS]` logs |
| **Animation but no sound** | Check Foundry's **Interface Volume** slider |
| **Wrong target** | Verify `game.user.targets` or pass explicit `targets` |
| **Provider not registering** | Ensure `systemId` matches `game.system.id` |
| | `console.log(game.modules.get('antifriz-roleplay-stuff')?.api)` |
| **Aura doesn't appear** | Check: Item → 🛡️ Defensive FX → enable both main toggle AND "Shield Aura" |
| | Aura mode "reactive" has no persistent visual |

---

## 12. Best Practices

### DO ✅

- **Clean up hooks** in `destroy()` — use `Hooks.off()` with saved hook IDs
- **Use `systemId`** to scope your provider to your system
- **Pass `shotEvents`** when your system knows hit/miss/jam results
- **Send `jam` events** for malfunctions — suppresses confusing gunshot sounds
- **Test without Sequencer** — ensure sounds still work
- **Call `auraDeactivate` or `shieldOverload`** when a shield ends — otherwise the loop stays forever

### DON'T ❌

- Don't store Token references — they can become stale; resolve at trigger time
- Don't modify item flags from your provider
- Don't assume Sequencer is available
- Don't fire FX on every client — only the triggering user calls `playWeaponFx` (sync is internal)
- Don't send both `targets` and `shotEvents` — `shotEvents` takes priority
