# LEDWorld

**Version 2.0**

LEDWorld is a single-file, self-contained HTML application that procedurally generates planet-scale world maps rendered as glowing LED dot-matrix displays. Every world is deterministic — any world can be exactly reproduced from its seed. No server, no dependencies, no installation required.

It is a sibling project to [LEDBonsai](https://github.com/ReeseLloyd/LEDBonsai). The same LED aesthetic — soft circular dot kernels, dark panel background, ambient blue bleed between dots — applied to a 400×200 cell world map.

---

## Getting Started

Open `ledworld.html` in any modern web browser. A world generates automatically on load.

- Click **⟳ New World** to generate a random new world.
- Type any number (1–9,999,999,999) into the **Seed** field and press Enter to generate a specific world.
- The seed is written into the URL after each generation — copy the URL to share or bookmark an exact world.

---

## What It Generates

### Grid

| Property | Value |
|---|---|
| Grid size | 400 × 200 cells |
| Canvas size | 1600 × 800 px (CELL = 4 px) |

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
| Deep Ocean | Water, depth > 55% | `#0C1C5F` Dark navy |
| Ocean | Water, moderate depth | `#143791` Mid blue |
| Coast | Water, shallow (≤15% depth) | `#2D69AF` Light blue |
| Ice | Land, temp < 0.15 | `#C8D7F0` Cold blue-white |
| Tundra | Land, temp 0.15–0.30 (also cold/dry boreal) | `#5A6E55` Pale grey-green |
| Taiga | Land, temp 0.30–0.50, moisture > 0.35 | `#1E553C` Dark conifer green |
| Temperate Forest | Land, temp 0.50–0.70, moisture > 0.45 | `#288237` Medium green |
| Grassland | Land, temp 0.50–0.70, moisture 0.25–0.45 | `#69A02D` Yellow-green |
| Shrubland | Land, temp 0.50–0.70, moisture < 0.25 | `#82783C` Tan-olive |
| Desert | Land, hot, moisture < 0.22 | `#C3A03C` Sandy yellow |
| Savanna | Land, hot, moisture 0.22–0.40 | `#9B8C2D` Golden |
| Tropical Forest | Land, hot, moisture 0.40–0.62 | `#19782D` Deep tropical green |
| Rainforest | Land, hot, moisture > 0.62 | `#0A5F1E` Dark emerald |
| Mountain | High elevation, temp ≥ 0.35 | `#6E645A` Grey-brown rock |
| Snow Peak | High elevation, temp < 0.35 | `#E1E6EB` Near-white snow |
| River | Land, high flow accumulation | `#3C82D2` Bright cerulean |

### Rendering

Each cell is drawn as a soft circular dot (quadratic falloff kernel) into an ImageData buffer — the same rendering approach as LEDBonsai. Land cells receive hillshading (light from upper-left) for terrain relief. Ocean cells receive depth-based darkening for a bathymetry effect. A faint blue ambient fills the inter-dot gaps across the whole panel.

### Simulation

Once generated, the world runs a live climate simulation. A **year counter** displays the elapsed time. Use **⏸ Pause / ▶ Play** to freeze or resume, and the **×1 / ×10 / ×100 / ×1000** speed buttons to control simulation rate. Speed is preserved in the share URL.

Each simulated year, temperature bands shift north and south following a sinusoidal seasonal cycle. The polar ice caps visibly breathe: expanding in winter and contracting in summer. The equatorial belt is unaffected; the effect is strongest at the poles. Rivers are fixed geographical features and do not change with the seasons.

Biome colour transitions are smoothed: each cell's rendered colour exponentially approaches its current biome target rather than snapping instantly. This eliminates flickering at biome boundaries and gives the ice caps a soft pulse rather than a hard blink. The world loads paused; press **▶ Play** to start the simulation.

Layered on top of the seasonal cycle is a long-term **climate drift**: a slow sinusoidal global temperature offset with a 300-year period. Unlike seasons (which are strongest at the poles), drift affects all latitudes equally. During warm phases deserts expand and ice retreats; during cold phases glaciers advance and forests contract. The drift amplitude is ±0.07 temperature units — roughly half the seasonal amplitude — producing a visible but gradual effect best observed at ×10 or higher speed.

Beneath both of these is a deep-time **glacial cycle** with a 2,000-year period. Like seasons, its temperature effect is latitude-weighted — strongest at the poles and zero at the equator — so ice sheets visibly advance from both poles toward mid-latitudes during cold phases and retreat during warm interglacials. Sea level shifts in phase with global temperature: warm interglacials flood low-lying coastlines while glacial maxima expose continental shelves. The sea level shift is ±0.020 normalised elevation units, producing visible coastline changes best observed at ×100 or higher speed.

**Rain belts** move too. The latitude moisture bands slide north and south over 1,300 years, while the subtropics swing between arid and green over 900 years, so deserts and forests trade places. The RAIN meter shows this second cycle (amber = arid, blue = green). Both start at zero, so a world's year-0 map does not depend on them.

**Vegetation** is alive. Burned, thawed or newly exposed land regrows from bare soil through grass and shrub to its mature biome, taking roughly 60 years in warm, wet places and up to 250 in cold or dry ones. It adapts to changes in rainfall with a lag of about 40 years, so forests can outlive the climate that grew them. Fuel builds up as plants mature.

**Wildfires** need that fuel. Recent scars act as firebreaks, and fire risk rises with heat, dryness, dying forest and occasional worldwide droughts. The result is boom and bust: quiet spells that can last a century or more, then large fires. Ice, rivers and water do not burn.

Rare **volcanic eruptions** (about one per 800 years on average) spread ash and cool the whole planet for decades, visibly shifting biomes.

Every simulated year is computed, so the same seed gives the same history at any speed. If the browser cannot keep up, or the tab is hidden, the clock slows or waits rather than skipping years.

### URL Parameters

| Parameter | Description |
|---|---|
| `seed` | World seed (integer 1–9,999,999,999). Fully reproduces the world. |
| `speed` | Simulation speed multiplier: `1`, `10`, `100`, or `1000`. Default `1`. |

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

- **Interaction** — click any cell to inspect its biome, temperature, moisture, and elevation values
- **Export** — save the current world state as a PNG or share URL

---

## Version History

| Version | Changes |
|---|---|
| **2.0** | Living world: moving rain belts and desert/green cycles, vegetation that regrows in stages and lags the climate, and boom-and-bust wildfires driven by fuel, dryness and drought; RAIN meter added. Maps are unchanged, but fire histories differ from v1.9 |
| **1.9** | Simulation fixes: eruptions no longer cluster or go missing (properly mixed per-year random streams); volcanic winter now visible; fire follows current climate and sea level; no years skipped on large time jumps. Maps are unchanged, but fire and eruption histories differ from v1.8 |
| **1.8** | Redesign volcano lifecycle: three distinct phases (eruption glow → cooling lava → ash cloud), all force-setting colours to be visible at any speed; ash is pale warm grey (lighter than mountain terrain); fix clipping bug that limited glow to 4-cell radius; probability 1/500→1/800; add COOLING_END and COOLING_RADIUS constants |
| **1.7** | Fix volcanism: seed stored on world object so eruptions are world-specific; eruption glow force-set to bypass smooth blending (was invisible at high speed); radius 5→8 cells, duration 5→12 years, probability 1/800→1/500 |
| **1.6** | Wildfire and volcanism: CA fire spread through flammable biomes with wind bias and charred recovery; rare volcanic eruptions with expanding ash cloud and volcanic winter temperature depression |
| **1.5** | Brighter ice and snow peak colours to compensate for softening from biome blending |
| **1.4** | Soft biome transitions: biome colours blend smoothly across temp/moisture thresholds (±0.05 blend zone) and at land/water and land/mountain elevation boundaries; rivers remain crisp |
| **1.3** | Rivers extend through exposed seabed during glacial low-sea periods: flow directions now computed for submarine cells so river mouths trace to the new shoreline |
| **1.2** | Glacial sea level amplitude increased 0.020→0.050 for clearly visible coastline shifts |
| **1.1** | Climate meters: season dot hides at ×10+ speed (too jittery); drift dot hides at ×1000 speed |
| **1.0** | Climate cycle meters: three small bipolar indicators (SEASON, DRIFT · 300yr, GLACIAL · 2000yr) showing current phase of each cycle; cold blue at winter/glacial extreme, amber at summer/interglacial extreme |
| **0.9** | Glacial cycles: 2,000-year ice age oscillation advances polar ice sheets toward mid-latitudes and shifts coastlines as sea level rises and falls |
| **0.8** | Mountain cold tops: stronger elevation cooling (0.38→0.65) and elevation-dependent snow line so high tropical peaks show snow caps |
| **0.7** | Long-term climate drift: slow 300-year sinusoidal global temperature cycle; deserts expand in warm phases, glaciers advance in cold phases |
| **0.6** | Smoothed biome transitions: per-cell RGB colour blending eliminates flickering; world loads paused |
| **0.5** | Speed control: ×1/×10/×100/×1000 buttons; speed preserved as URL parameter |
| **0.4** | Phase 2 start: seasonal simulation with year counter; polar ice caps breathe with north/south temperature cycle; generate() now exposes temp, moist, and rivers arrays for future simulation layers |
| **0.3** | Expanded seed range to 10 digits (1–9,999,999,999) |
| **0.2** | Upgraded to 400×200 LED grid (CELL=4); 4× cell count, more visible river and terrain detail |
| **0.1** | Initial release: full world generation pipeline (heightmap, moisture, temperature, biomes, rivers); 200×100 LED grid; seed + URL sharing |
