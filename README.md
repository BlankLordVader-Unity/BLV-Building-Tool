# BLV Building Tool — Unity 6 (URP)

**Modular Scene-View Grid & Snap Building Editor + Procedural Building Generator + Stylized Fantasy Starter Kit** by **BlankLordVader (BLV)**.

- **Official 2K Feature Trailer (YouTube):** https://youtu.be/HBZWGPu2G2I
- **Online Manual (DE / EN / FR / ES / PT):** https://blanklordvader-unity.github.io/BLV-Building-Tool/
- **Offline Manual (in this package):** `Docs/ModularGridBuilder_Manual.html` (also opens directly via the **`📖 Manual / Wiki`** button inside the editor)
- **Support & Bug Reports:** https://github.com/BlankLordVader-Unity/BLV-Building-Tool/issues
- **Unity Version:** Unity 6 (6000.0+, URP)

---

## 1. Quick Start

1. Open the editor in Unity via **`Tools → BLV Building Tool → Open Building Editor`** (opens automatically once per session).
2. Switch freely at the top between:
   - **`🧱 Build (Grid)`** — Modular Scene-View Grid & Snap Building Editor
   - **`🏰 Building Generator`** — 1-Click Procedural Building Generator
3. **Create & Link a Building Container (`Build Container`)**: Click **`+ New`** at the bottom (or drag an existing building root GameObject from the Hierarchy into the **`Build Container`** field). Magnet Snapping, Auto-Battlements, Auto-Roof, Auto-Window, Mesh-Bake & Prefab Export use this container.
4. Pick any category tab (`Timber`, `Stone`, `Sandstone`, `Wood`, `Clay Roof`, `Slate Roof`, `Tower 45°`, `Details`, or your own **`★`** Custom Categories) and click a 3D preview card.
5. Click **`💾 Prefab`** to save your building to `Assets/Saved_GridBuildings/` or **`⚡ Bake Mesh`** to combine it by material into 1 optimized performance mesh + prefab (original stays untouched!).

---

## 2. Core Features

### 5 Building Modes (`[1]`–`[5]`)
1. **`1: Single`** — Place a single piece at the green ghost preview.
2. **`2: Wall`** — Drag straight or 45° diagonal walls, fences, or battlements in 1 Undo step.
3. **`3: Area`** — Drag a rectangle to fill floors & foundations in 1 Undo step.
4. **`4: Swap`** — 1-click in-place replacement of any existing wall with the selected piece (or custom asset).
5. **`5: Select`** — Ghost OFF for standard Unity selection & gizmos + blue hover outline for Right-Click Context Menu & Eyedropper.

### Procedural Building Generator (`🏰 Building Generator`)
- **7 Architectural Presets:** Cottage, L-House, Blacksmith, Bakery, Tavern, Windmill (with 3D Windmill Sails), and Terrace House.
- **6 Built-in Material Styles + Custom Categories (`★`):** Half-Timber, Stone, Pure Stone, CleanStone, Wood, Sandstone, plus any user-defined custom category.
- **Customizable Options:** 3 Roof Styles (Clay Tiles, Slate, Battlements), 1–3 Stories, Terrace/Porch Mode (None / Open / Covered), Decor & Torches, Chimneys, Seed & Randomizer (`🎲`), automatic Faction Tinting, and 1-Click **`🧱 Edit in Build`**.

### Smart Snapping & Automation
- **Magnet & Surface Snapping:** 90° corners, T-junctions, 45° diagonals, round tower centers, `WallSurface`, and `FloorSurface`.
- **Smart Occluded-Window Auto-Swap (`🪟 Auto-Window` & `🪟 Fix Windows`):** Automatically replaces windows blocked by intersecting walls, wings, battlements, roofs, or stairs with the exact matching solid wall prefab (Undo-safe, preserves faction materials).
- **Dynamic 1×1m Wall Auto-Framing:** Free-drawn 1×1m walls (`Timber`, `Stone`, `Wood`) automatically place 1m oak edge beams only along exposed outer edges while keeping interior seams seamless.
- **1-Click Generators:** `+ Auto-Battlements`, `+ Auto-Roof (Clay / Slate)`, `+ 90° Tower Corner`, `+ 360° Tower Ring`.

### Fast Workflow & Customization
- **Right-Click Context Menu:** Replace (across all built-in & custom categories), Eyedropper, Faction, Rotate, Duplicate (`+4m`), Open Inspector, Delete.
- **Eyedropper (`I` / Middle-Click), Live Search (`🔍`), Variation Brush (`🎲`), Mirror Flip (`F`).**
- **Custom Categories (Drag & Drop):** Drop any Prefabs or FBX models into custom tabs (`FloorSurface`, `WallSurface`, `GridOnly`), stored persistently in `GridBuildingLibraryAsset`.
- **Dynamic Factions & Custom Shaders:** Non-destructive material clones (`Materials/Factions/`), custom tint colors, or direct custom Material / URP Shader Graph assignment.
- **Customizable UI (`⚙`) & 5-Language Interface:** DE, EN, FR, ES, PT.

---

## 3. Keyboard Shortcuts (`⌨ Build` active)

| Key | Action |
|---|---|
| `Left Click` | Place piece / Drag wall line or area / Swap wall |
| `Shift + Left Click` | Delete piece under cursor (Undo-safe) |
| `Shift + Mouse Wheel` | Adjust build height live `±0.5m` |
| `R` | Rotate `90°` (`45°` on round towers) |
| `Q` / `E` | Rotate `-45°` / `+45°` |
| `F` | Mirror / Flip corner stairs & asymmetric pieces |
| `G` / `Shift + G` | Auto-Architecture: trim full wall side or stack corner pillars / wrap entire building or tower ring in 1 click |
| `1`–`5` | Switch Build Mode (Single / Wall / Area / Swap / Select) |
| `M` / `B` | Toggle Magnet Snapping / Pause or Resume Building |
| `PageUp` / `PageDown` | Change floor height `±4.0m` |
| `I` / `Middle Click` | Eyedropper (pick piece, rotation & height as brush) |
| `Right Click` (short) | Open Scene-View Object Context Menu |

---

## 4. Included Starter Kit (8 Categories, 301 Prefabs with MeshCollider)

- **Half-Timber (Fachwerk):** 1×1m Dynamic Wall, 2m/4m/2×4m/1×4m walls, cross-braced wall, windows, door wall, half header, gables, stairs + 4×2m corner stairs, floors/fillers/45° triangles, bay window & dormer.
- **Stone (Wood-Trim, Pure Stone & Clean Masonry):** 1×1m Dynamic & Pure Stone walls, 2m/4m/2×4m/1×4m walls, windows, foundations, blocks/wedges, floors/fillers/45° triangles, stairs + block/corner stairs, pillars, battlements, arcades, bridge arches & stone bay window.
- **Sandstone:** Complete 37-piece modular set (1×1m, 2m/4m walls, pure walls, windows, foundations, floors, stairs, pillars, battlements, arcades, bridge arch, bay window, sandstone gate & 45° round towers).
- **Wood:** 1×1m Dynamic Wall, 2m/4m/2×4m/1×4m walls, windows, door wall, half header, floors/triangles, 2m/4m/corner stairs, oak beams, pillars, 4m & low/corner porch posts, railings, fences, palisade & gate.
- **Clay & Slate Roofs (3D Shingles):** Complete 2m & 4m sets (slope, outer/inner corners, flat roof, pyramid, ridge, half-hip).
- **Round Towers 45°:** Seamless 45°/90° round towers in **Half-Timber, Wood, Sandstone, Stone (Wood-Trim) & Pure Stone** + battlements, floors, roofs & 360° cone roofs (Clay & Slate).
- **Details:** Village/fortress/arch doors, 4m castle gates (classic, stone-beam, wood-beam), wall torch, **3D Windmill Sails**, **3 Metal Chimneys** (Crooked, Elbow, Double), **3 Stone Chimneys** (Stepped, Tall-Narrow, Broad-Shoulder), **Wooden Balconies (2m & 4m)** & 1m oak frame beam.

---

## 5. Changelog

### v1.2.0
- **New:** **Auto-Architecture (`[G]` & `[Shift + G]`):** Automatically populate entire wall sides with roof/wall cornices & arch friezes (including 90° corners), stack dynamic relief pillars & corner quoins across all stories, or wrap entire buildings/towers in 1 click with duplicate protection.
- **New:** **3D Roof Finial & Gable Snapping:** Roof Finials (`★`) auto-center onto pyramid, cone, gable, and ridge peaks; 4m Gable Trims snap flush onto gables and upper wall edges.
- **Improved:** **Editor Performance & Instant Hotkeys:** Cached scene-mesh & raycast queries eliminate Scene View stalls on large castles (5,000+ meshes), remove the continuous repaint loop, and make all hotkeys respond immediately from both Scene View and the Editor window.
- **New Starter Kit Items (+46 Prefabs → 301 total, 0 missing materials):**
  - 4 Shuttered Window Walls (`Half-Timber`, `Stone`, `Sandstone`, `Wood`)
  - 10 Architectural Facade, Corner & Roof Trim pieces × 4 materials (`Stone`, `Sandstone`, `Half-Timber`, `Wood` = 40 Prefabs): Dynamic 1m Relief Pillar (`ModularPillarReliefController` with 4 carved variants + corbel crown, 0 runtime Update overhead), 4m Corner Quoin, 4m Wall Buttress, 1m Roof Cornice & 90° Corner, 1m Wall Belt & 90° Corner, 1m Arch Frieze, 1m Roof Finial, and 4m Gable Trim Slope.

### v1.1.0
- **New:** **Procedural Building Generator (`🏰 Building Generator` tab)** with 7 architectural presets (Cottage, L-House, Blacksmith, Bakery, Tavern, Windmill, Terrace House), 6 built-in material styles + Custom Categories, 3 roof styles, 1–3 stories, Open/Covered Terraces, Chimneys, Decor, Seed/Randomizer & 1-click `Edit in Build`.
- **New:** **Smart Occluded-Window Auto-Swap (`🪟 Auto-Window` & `🪟 Fix Windows`)** — automatically swaps occluded windows for matching solid walls (Undo-safe, preserves faction materials).
- **New:** **Dynamic 1×1m Wall Auto-Framing** — automatic 1m oak outer-edge beams on free-drawn 1×1m walls with seamless interior seams.
- **New:** **Mirror / Flip Hotkey (`F`)** for corner stairs and asymmetric modular parts.
- **New Starter Kit Items (+29 Prefabs → 255 total):**
  - 5 Dynamic 1×1m Walls (Half-Timber, Stone, Pure Stone, Wood, Sandstone) + 1m Oak Frame Beam
  - Half-Timber & Wood 45° Round Tower Sets (Wall, Window, Door each)
  - Wood Stairs (2m, 4m, 4×2m Corner) & Half-Timber Corner Stairs (4×2m)
  - 3D Windmill Sails, 3 Metal Chimneys (Crooked, Elbow, Double), 3 Stone Chimneys (Stepped, Tall-Narrow, Broad-Shoulder), Wooden Balconies (2m & 4m) & 4 Low/Corner Porch Posts

### v1.0.0
- Initial release: Modular Scene-View Grid & Snap Building Editor (5 Build Modes, Smart Snapping, Right-Click Context Menu, Eyedropper, Live Search, Variation Brush, Custom Drag & Drop Categories, Dynamic Factions & Custom Shaders, 1-Click Mesh Bake, 5-Language UI) + 226 Starter Kit Prefabs & 7-Building Showcase Scene.
