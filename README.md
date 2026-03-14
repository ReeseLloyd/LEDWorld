# LEDWorld

**Version 0.1**

LEDWorld is a single-file, self-contained HTML application that procedurally generates planet-scale world maps rendered as glowing LED dot-matrix displays. Every world is deterministic — any world can be exactly reproduced from its seed. No server, no dependencies, no installation required.

It is a sibling project to [LEDBonsai](https://github.com/ReeseLloyd/LEDBonsai). The same LED aesthetic — soft circular dot kernels, dark panel background, ambient blue bleed between dots — applied to a 200×100 cell world map.

---

## Getting Started

Open `ledworld.html` in any modern web browser. A world generates automatically on load.

- Click **⟳ New World** to generate a random new world.
- Type any number (1–99999) into the **Seed** field and press Enter to generate a specific world.
- The seed is written into the URL after each generation — copy the URL to share or bookmark an exact world.

---

## What It Generates

### Grid

| Property | Value |
|---|---|
| Grid size | 200 × 100 cells |
| Canvas size | 1000 × 500 px (CELL = 5 px) |
| Upgrade path | Change `W=400, H=200, CELL=4` for 4× detail |

### Generation Pipeline

Each world is produced in a deterministic seven-step pipeline from the seed:

| Step | Description |
|---|---|
| **1. Heightmap** | Domain-warped fractional Brownian motion (6-octave Perlin noise). A second noise layer warps the sample coordinates before the main heightmap is evaluated, producing organic coastlines rather than smooth blobs. |
| **2. Adaptive thresholds** | Sea level is set at the 55th elevation percentile (≈55% water, 45% land). Mountain line is set at the 88th percentile (top 12% of land becomes mountains). These percentile-based thresholds guarantee consistent water/land ratios regardless of seed. |
| **3. Rain shadow** | A west→east prevailing wind scan accumulates dryness behind mountain ranges and decays it with distance. Creates realistic arid zones on the leeward side of mountain belts. |
| **4. Moisture map** | Blends a noise-based variation layer with latitude moisture bands: equatorial wet belt, subtropical dry belt (~30° equivalent), temperate moderate, polar dry. Rain shadow is subtracted to produce the final per-cell moisture value. |
| **5. Temperature** | Latitude cosine gradient (hot equator, cold poles) modified by elevation (mountains up to 38% cooler than surrounding lowlands). |
| **6. Biome classification** | Each land cell is classified by its temperature × moisture combination. Water cells are classified by depth. See [Biomes](#biomes) below. |
| **7. Rivers** | Flow-accumulation routing: water flows from each land cell toward its steepest downhill neighbour; cells that drain large upstream areas become visible rivers. |

### Biomes

| Biome | Conditions | Colour |
|---|---|---|
| Deep Ocean | Water, depth > 55% | Dark navy |
| Ocean | Water, moderate depth | Mid blue |
| Coast | Water, shallow (≤15% depth) | Light blue |
| Ice | Land, temp < 0.15 | Cold blue-white |
| Tundra | Land, temp 0.15–0.30 (also cold/dry boreal) | Pale grey-green |
| Taiga | Land, temp 0.30–0.50, moisture > 0.35 | Dark conifer green |
| Temperate Forest | Land, temp 0.50–0.70, moisture > 0.45 | Medium green |
| Grassland | Land, temp 0.50–0.70, moisture 0.25–0.45 | Yellow-green |
| Shrubland | Land, temp 0.50–0.70, moisture < 0.25 | Tan-olive |
| Desert | Land, hot, moisture < 0.22 | Warm sandy yellow |
| Savanna | Land, hot, moisture 0.22–0.40 | Golden |
| Tropical Forest | Land, hot, moisture 0.40–0.62 | Deep tropical green |
| Rainforest | Land, hot, moisture > 0.62 | Dark emerald |
| Mountain | High elevation, temp ≥ 0.35 | Grey-brown rock |
| Snow Peak | High elevation, temp < 0.35 | Near-white snow |
| River | Land, high flow accumulation | Bright cerulean |

### Rendering

Each cell is drawn as a soft circular dot (quadratic falloff kernel) into an ImageData buffer — the same rendering approach as LEDBonsai. Land cells receive hillshading (light from upper-left) for terrain relief. Ocean cells receive depth-based darkening for a bathymetry effect. A faint blue ambient fills the inter-dot gaps across the whole panel.

### URL Parameters

| Parameter | Description |
|---|---|
| `seed` | World seed (integer 1–99999). Fully reproduces the world. |

---

## Tech Stack

- Vanilla HTML, CSS, and JavaScript only — no frameworks, no libraries, no CDNs
- Single `.html` file — no build step, no server required
- Works when opened directly as a local file (`file://`)

---

## Repo Structure

```
ledworld.html   ← the application (always the current version)
README.md       ← this file
CLAUDE.md       ← AI assistant instructions
.gitignore
```

---

## Versioning

- Every change gets a new version number
- Minor version increments for all changes (e.g. `0.1` → `0.2`)
- Major version increment for significant structural changes
- Version history tracked in this README

---

## Roadmap

The generation phase (v0.1) is complete. The following phases are planned in order:

### Phase 2 — Climate Simulation

The generation pipeline already separates temperature and moisture into independent arrays, making the simulation layer straightforward to add.

- **Seasons** — temperature bands pulse north/south with a year counter; polar ice caps breathe visibly in and out
- **Year counter** — one simulated year per real second; displayed on-screen
- **Biome transition** — cells gradually shift biome when temperature or moisture crosses a threshold; transitions are smoothed over several years to avoid flickering
- **Long-term climate drift** — slow baseline temperature shift over centuries; deserts expand, forests recede, glaciers advance
- **Glacial cycles** — ice sheets advance from poles over millennia, then retreat; the defining slow visual

### Phase 3 — Dynamic Systems

- **Wildfire** — CA-style fire propagation through dry biomes (Desert, Savanna, Grassland); spreads based on wind direction and moisture; regrowth follows
- **Sea level change** — tied to ice volume; ice age onset raises sea level as water locks in ice sheets; melt lowers it; coastlines visibly shift
- **Volcanic events** — occasional eruptions cool global temperature for a period; visible ash spread

### Phase 4 — Civilisation Layer

- **Settlements** — emerge in temperate, high-moisture, low-elevation zones; displayed as bright dots
- **Spread** — expand along rivers and coasts; slower across mountains and deserts
- **Trade routes** — visible paths connecting settlements along rivers and coastlines
- **Collapse** — civilisations shrink or disappear in response to drought, climate shift, or overcrowding; new ones emerge elsewhere
- This phase is intentionally kept abstract — no names, no text, just glowing patterns of emergence and collapse over time

### Future Considerations

- **Resolution upgrade** — increase to 400×200 grid (CELL=4) for 4× cell count and more visible river detail; the architecture supports this with a single constant change
- **Interaction** — click any cell to inspect its biome, temperature, moisture, and elevation values
- **Export** — save the current world state as a PNG or share URL

---

## Version History

| Version | Changes |
|---|---|
| **0.1** | Initial release: full world generation pipeline (heightmap, moisture, temperature, biomes, rivers); 200×100 LED grid; seed + URL sharing |
