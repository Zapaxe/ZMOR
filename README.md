
# Zap's Model Only Resources (ZMOR)

Zap's Model Only Resources (ZMOR) is a client-side Fabric mod for Minecraft that tries to do cosmetics using resource packs, that gives you complete control over how custom resource packs and item textures are rendered. It allows you to selectively apply custom resource pack armor, items, and models to your local character while keeping clean default textures for other players, mobs, armor stands, and item frames.

---

## Prerequisites
- Java 25 (required for Minecraft 26.4 / Fabric Loader 0.20.1)
- Fabric API
- Mod Menu (For Configuration Of the Mod)
---
## Features
- Local-Only Texture Isolation
- Item Whitelist & Catalog
- Per-Item Resource Pack Assignment
- Main Override & Fallback Base Pack Selectors
- Peer Texture Synchronization (Experimental)

---

## Supported Versions

- 1.21.11
- 26.1.x
- 26.2
- 26.3
- **26.4.x** (current — supports Minecraft 26.4 and 26.4.1; built with Fabric Loader 0.20.1, Fabric API 0.169.4+26.4, Loom 1.19.7, Gradle 9.8.1)
---

## Configuration

Access the configuration interface in-game via **Mod Menu** -> **ZMOR**.

### Configuration Options
* **Other Players**: Enable or disable custom textures rendering on other players.
* **Mobs & Armor Stands**: Enable or disable custom armor on mobs and armor stands.
* **Item Frames**: Enable or disable custom textures in item frames.
* **Sync Peer Packs**: Enable or disable receiving custom pack textures from peers.
* **Item Whitelist Filter**: Manage which items are affected by custom texture isolation.
* **Main Override Pack**: Choose the primary custom resource pack source.
* **Fallback Base Pack**: Choose the fallback texture pack for non-local entities.

---

## License

Distributed under the [**LGPLv3 License**](https://github.com/Zapaxe/ZMOR/blob/main/LICENSE). Created by [**Zapaxe**](https://github.com/Zapaxe).
