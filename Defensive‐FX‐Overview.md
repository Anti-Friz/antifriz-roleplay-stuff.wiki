# Defensive FX Overview

> 🏠 [Back to Home](Home) | 💥 [Weapon FX Overview](Weapon-FX-Overview) | 📖 [Provider Guide](Weapon-FX-Provider-Guide)

---

## What is Defensive FX?

Defensive FX adds **reactive visual effects on the defender's token** — shield flashes, armor spark deflections, force field auras, and overload explosions. It's the counterpart to [Weapon FX](Weapon-FX-Overview) (which handles the attacker's effects).

---

## Features

### 🛡️ Shield Hit
Directional flash when a shield absorbs damage. The effect is oriented based on the attacker's position.

### ⚔️ Armor Deflect / Penetrate
- **Deflect** — sparks / ricochet effect when the armor save succeeds
- **Penetrate** — blood / damage effect when the armor save fails

### 🔮 Shield Aura (Persistent Effects)
Force fields and energy barriers with a full lifecycle:

```
Activate → [Intro] → [Persistent Loop] → [Outro] (deactivate)
                                       → [Explosion] (overload)
```

### 💥 Shield Overload
Dramatic collapse effect when a shield's HP reaches zero — explosion/shatter at the defender's position.

---

## Effect Types

| Type | When | Visual | Directional |
|------|------|--------|-------------|
| **Shield Hit** | Shield absorbs damage | Brief flash | ✅ (faces attacker) |
| **Armor Deflect** | Armor save succeeds | Sparks / ricochet | ✅ (faces attacker) |
| **Armor Penetrate** | Armor save fails | Blood / damage | ✅ (faces attacker) |
| **Aura Activate** | Shield turns on | Intro → persistent loop | ❌ (centered on token) |
| **Aura Deactivate** | Shield turns off | Loop fades → outro | ❌ |
| **Shield Overload** | Shield HP = 0 | Loop ends → explosion | ❌ |

---

## Aura Modes

| Mode | Persistent Visual | Flash on Hit | Use Case |
|------|-------------------|-------------|----------|
| **Permanent** | ✅ Loop stays until deactivated | ✅ | Energy shields, force fields |
| **Rounds** | ✅ Provider calls deactivate after N rounds | ✅ | Timed buffs, temporary barriers |
| **Reactive** | ❌ No persistent loop | ✅ Brief flash only | Reactive armor, refractor fields |

---

## Aura Lifecycle

### Normal Deactivation

```
auraActivate(item, token)
     │
     ▼
 [Intro effect plays]
     │
     ▼
 [Persistent loop starts]  ◄── Effect stays on token, moves with it
     │
     ... time passes, combat happens ...
     │
     ▼
auraDeactivate(item, token)
     │
     ▼
 [Loop fades out]
     │
     ▼
 [Outro effect plays]
```

### Overload (Shield Collapse)

```
auraActivate(item, token)
     │
     ▼
 [Intro → Persistent loop]
     │
     ... shield takes damage ...
     │
     ▼
shieldOverload(item, token)
     │
     ▼
 [Loop ends abruptly]
     │
     ▼
 [Overload explosion at token]
```

---

## Configuration (UI)

Access via the 🛡️ button on any Item sheet header (requires "Enable Weapon FX" in module settings).

### Sections

| Section | Description |
|---------|-------------|
| **Enable Defensive FX** | Master toggle for this item |
| **Shield Hit** | Effect file, scale, color for hit flash |
| **Armor Deflect** | Effect for successful armor save |
| **Armor Penetrate** | Effect for failed armor save |
| **Shield Aura** | Intro / loop / outro / overload effect files |
| **Aura Mode** | Permanent / Rounds / Reactive |
| **Sounds** | Hit sound, deflect sound, overload sound |

---

## Integration

### For System Developers

Use [convenience methods](Weapon-FX-Provider-Guide#convenience-methods) from the Provider API:

```javascript
Hooks.on('antifriz-roleplay-stuff.registerProviders', (api) => {
   api.registerFxProvider({
      id: 'my-system-defense',
      label: 'My System Defensive FX',
      systemId: 'my-system',

      init() {
         this._hookId = Hooks.on('my-system.damageApplied', (result) => {
            const { defenderToken, attackerToken, shieldItem, armorItem } = result;

            // Shield absorbed damage
            if (shieldItem && result.shieldAbsorbed > 0) {
               api.shieldHit(shieldItem, defenderToken, attackerToken);
            }

            // Armor deflected
            if (armorItem && result.armorSaved) {
               api.armorDeflect(armorItem, defenderToken, attackerToken);
            }

            // Armor penetrated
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

### For Users (Macros)

```javascript
const api = game.modules.get('antifriz-roleplay-stuff')?.api;
const token = canvas.tokens.controlled[0];
const attacker = Array.from(game.user.targets)[0];

// Shield hit
const shield = token.actor.items.getName('Refractor Field');
if (shield) await api.shieldHit(shield, token, attacker);

// Force field on/off
const ff = token.actor.items.getName('Rosarius');
if (ff) {
   await api.auraActivate(ff, token);
   // ... later ...
   await api.auraDeactivate(ff, token);
}
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Aura doesn't appear** | Check: Item → 🛡️ Defensive FX → enable main toggle AND "Shield Aura" |
| | Mode "reactive" has no persistent visual — it only flashes on `shieldHit` |
| **Aura stays forever** | Call `auraDeactivate` or `shieldOverload` to end it |
| **No directional effect** | Pass `attacker` token so the effect can orient itself |
| **Without Sequencer** | Builtin renderer draws a simple PIXI ring (no animation files needed) |

---

## See Also

- [Weapon FX Overview](Weapon-FX-Overview) — attacker-side effects
- [Provider Guide — Defensive FX](Weapon-FX-Provider-Guide#8-defensive-fx) — full integration details
- [Provider Guide — API Reference](Weapon-FX-Provider-Guide#10-api-reference) — method signatures
- [Home](Home) — module overview
