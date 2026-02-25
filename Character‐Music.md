# Character Music

> 🏠 [Back to Home](Home)

---

## Overview

Per-actor and per-item music player — attach theme songs, combat tracks, and ambient music directly to characters and items.

---

## Features

- **Multiple tracks per actor/item** — organize by customizable categories (Theme, Combat, Dramatic, Ambient, etc.)
- **Built-in player** — play, pause, stop, seek bar, volume control
- **GM Broadcast** — stream a track to specific players or all connected clients via socket
- **Permission system** — per-track visibility: Everyone, Owner, GM Only, or Custom player selection
- **Persistent storage** — music data stored as actor/item flags, survives export/import
- **Real-time sync** — socket.io synchronization across all clients

---

## Usage

1. Open any Actor or Item sheet
2. Click the 🎵 **Music** button in the header
3. Add tracks using the file picker
4. Assign categories and permissions
5. Click play — or use **Broadcast** to stream to other players

---

## Categories

Categories are customizable via **Module Settings → Music Categories** (GM only). Default categories:

- 🎵 Theme
- ⚔️ Combat
- 🎭 Dramatic
- 🌿 Ambient
- 🎲 Other

Categories can be created, renamed, reordered (drag & drop), and deleted.

---

## Permissions

Each track can be set to:

| Level | Who can see/play |
|-------|-----------------|
| **Everyone** | All connected players |
| **Owner** | Only the actor/item owner |
| **GM Only** | Only the GM |
| **Custom** | Hand-picked player list |

---

## See Also

- [Portrait Gallery](Portrait-Gallery) — visual image galleries for actors/items
- [Home](Home) — module overview
