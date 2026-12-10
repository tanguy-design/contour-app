# Provenance corpus: source drop-in

Each dataset is converted to a small JSON file in this folder, then ingested by
`npx tsx scripts/ingest-corpus.ts`, which normalizes (hex → OKLCH → chromatic
hues), dedupes (perceptual + creator/work), and writes
`src/tools/palette/engine/sources/corpus.generated.ts`.

**One file per dataset**, e.g. `metbrewer.json`, `colorlisa.json`,
`wesanderson.json`, `ghibli.json`. Each file is an array of `RawCorpusEntry`:

```jsonc
[
  {
    "dataset": "metbrewer",
    "name": "The Cup of Tea",
    "colors": ["#B1615C", "#D88782", ...],// hex, any case; 3/4/6/8-digit OK
    "creator": "Mary Cassatt",            // optional
    "work": "The Cup of Tea",             // optional (drives the id + dedup)
    "provenance": "extracted",            // extracted (from the work) | inspired (hand-picked)
    "license": "CC0-1.0",                 // SPDX id; CC0-1.0 / MIT preferred
    "attributionRequired": false
  }
]
```

## Licensing gate (verify before adding a file)
The gate that matters is the **license on the color data**, not the subject. You
need explicit permission (CC0 / MIT) to reuse someone's compiled palette list;
default copyright ("no license") means you may not. Naming the source work in
the UI, be it a painting, film, or show title, is nominative use and is fine on
its own; the blocker for most franchise packs is that their *data* is unlicensed.

**Added so far:**
- **Art** (`provenance: "extracted"` for paintings; `"inspired"` for `morris`/`mvzlibrary`):
  `metbrewer` (CC0), `colorlisa` (MIT), `moma`, `vangogh`, `islamicart`, `hermitage`, `rothko`,
  `morris` (William Morris textiles), `mvzlibrary` (book spines) (all MIT),
  `harlem` (MIT): Harlem Renaissance artworks, per work + artist;
  `albumcolors` (MIT, `extracted`): Cheysson's _Album de Statistique Graphique_ statistical
  plates (palettes <3 distinct colors dropped; titles from the David Rumsey catalogue);
  `ggpomological` (CC0): one palette from the USDA Pomological Watercolors.
- **Screen & pop culture** (`provenance: "inspired"`): `wesanderson`, `ghibli` (medium
  variants), `tarantino`, `rdune`, `alphonse` (anime), `lotr`, `blueycolors` (Bluey, by
  character) (all MIT). Films credited by auteur/studio; anime/world by subject (no artist).
- **Games** (`provenance: "inspired"`): `joycon` (MIT): Nintendo game palettes by subject;
  `genshin` (MIT, `scale_colour_genshin`): Genshin Impact characters, by character. (Sibling
  `Genshinpalette` rejected: DESCRIPTION declares GPL-3 conflicting with its MIT LICENSE file,
  and its data is binary `.rda`.)
- **Music** (`provenance: "inspired"`): `shakira`, `taylorswift`, `metallicart`, `pearljam`,
  `fromthebottom`, `ggroove` (Radiohead album covers) (all MIT): album-cover palettes,
  credited by album + artist. (taylorswift deduped to one palette per album; metallicart kept
  studio albums only, dropped song palettes.)
- **Transit / wayfinding** (`provenance: "inspired"`): `metrobrewer` (CC0): metro & train
  line palettes by city → "Color from the {City} Metro".
- **Objects & materials** (`provenance: "inspired"`): `crayons` (MIT): Crayola specialty &
  historical packs (size-tier and current-standard packs dropped as redundant catalogs);
  `haribo` (MIT): Haribo candy product palettes; `RSkittleBrewer` (MIT): Skittles/M&M packs
  (R named colors resolved to hex); `ggkeyboard` (MIT): keycap sets (generic "pastel" and
  all-neutral "magic" dropped); `nbapalettes` (MIT): NBA jersey colors, base team palettes
  only (`_city`/`_retro`/`_statement` variants + broken `spurs` dropped; metrobrewer precedent).
- **Nature** (`provenance: "inspired"`): `futurevisions`, `ochre`, `natparkspalettes`,
  `nationalparkscolors`, `nationalparkcolors` (CC0), `feathers`, `tanagr`, `ggtrout`,
  `prakriti`, `sfecol`, `woodshole`, `birdcolors`, `poisonfrogs`, `nudibranch` (sea slugs),
  `soilpalettes`, `mncolors` (MN wildlife only; state-brand sets dropped), `sunsets` (CC0),
  `colRoz` (Australian wildlife & landscapes), `nycpalettes` (NYC cityscape/skyline/sunset
  photos, by landmark) (MIT unless noted).
  poisonfrogs codes are resolved to species/morph common names (e.g. "Strawberry Poison Frog
  (Blue Jeans)") via the package vignette; colRoz codes likewise (e.g. "Thorny Devil"), with
  the binomial kept where there's no distinct common name (Warramaba grasshoppers).
  The three parks packs are merged by park name: NatParksPalettes is primary; the other two
  (nationalparkscolors, nationalparkcolors) contribute only parks not already covered.
  Species/place palettes credit by subject
  (no artist) → "Color from {subject}".

**Skipped:**
- No/unclear data license: `dutchmasters`, `PNWColors`, `color-for-geoscience`, `cptcity`,
  `BirdBrewer`, `musculusColors`, `aqp` (also soil-color DB shape), `calecopal` (license is an
  unfilled template placeholder), `flag-colors`, `LaCroixColoR`, `MapPalettes`,
  `naturalette`, `waRhol`, `pjocolours`, `okcolors`, `wetherspoons` (cocktails),
  `RanglaPunjab` (no license / GPL-2).
- Non-commercial / non-free license: `severance` (CC BY-NC, NonCommercial), `cols4all-R`
  (aggregator of mixed-license series), `jonohey` (CC-BY single-designer design system).
- More album-cover/music sources skipped: `popthemes`/`rockthemes` (GPL-3), `peRReo`/`albumpl`/
  `nartefacts`/`SmashingPumpkins` (no license), `taylor` (binary `.rda`, not parseable; covered
  by tayloRswift), `AlbumCoverColors.jl` (no extractable hex), `technocolour` (only 2 obscure
  discrete palettes + internal hex inconsistency).
- More transit/games skipped: `rmg-palette` (GPL), `vbb-line-colors` (ISC but a line→color DB,
  + MetroBrewer overlap), `hong-kong-metro-palette`/`GeoDataViz`/`openfpga-palettes` (no license),
  Guangzhou gist + `Subway.tmTheme` (gist/editor theme), `Rokemon`/`pokepalettes.com` (~800 Pokémon,
  volume); plus retro-graphics tools (chrgfx, NesTiler, SuperFamiconv, pureRGB) and palette-from-image
  generators (steam-palettes, pokepalette, Spotify/cavasik): tools, not corpora.
- Heavy overlap with what's in: `rtist`. Two that look skipped but are not: `lisa` IS the
  source of `colorlisa.json`, and `nationalparkscolors` is in, minus the parks
  NatParksPalettes already covers.
- Wrong shape (continuous perceptual ramps, parked for a future "scientific" category):
  viridis/BIDS, `cmocean`, `cmcrameri`/`scico`, `cmastro`, `scicomap`, `ee-palettes`,
  `ee-cptcity`, `colour-datasets` (colorimetry data), `ScientificColorMaps`, cpt-city wrappers,
  `ColorSchemes.jl` (mixed licenses), editor themes (`savitsky.nvim`), NASA Panoply colorbars.
- Wrong shape (tool/demo/database, no fixed author-defined palettes): `earthtones`,
  `MaterialPalette`, `texturepalette`, `cpt2js` (parser), `Oregon_Geologic_Map_Demo` (demo),
  `line-colors` (CSV of single line colors), `square-flags` (one shared icon palette).
- Color reference / naming / catalog systems (not curated palettes): `lego-color-swatches`
  (full LEGO catalog), `legocolors` (name↔hex map), `XKCD-Colors` (name survey),
  `resistor-color-code-calculator` (app; fixed encoding standard).
- Weak subject / wrong shape / volume: `vibeColors` (abstract "vibe" palettes, no subject),
  `suezalla` (eclectic personal curation), `relper` (utility pkg, palettes incidental),
  `werpals` (vague "Disney-like" + scales), `palettetown` (~800 Pokémon would swamp the corpus),
  `pequod` (repo not found).
- Brand/UI color sets, not artwork: `harrypotter` (house colors), `trekcolors` (LCARS/factions),
  `nmfspalette` (NOAA brand), `washi` (WA Soil Health brand), `wfpthemes` (WFP brand; also GPL-3),
  `Redmonder` (Microsoft brand), `mncolors` state-brand sets (kept only its wildlife palettes).
- Not author-defined palettes: `ThemePark`, a ggplot *theme* package (named styling slots,
  no explicit palettes); composing a "palette" means us choosing which slots count, which is
  our judgment, not provenance. (Also `gameR`, GPL-3; `DresdenColor`/`LainOm`, no license.)

**GPL is copyleft, so incompatible**, even for great data: skipped `Manu` (GPL-3, NZ birds),
`fishualize` (GPL-2, fish), `bird_colours` (GPL-3), `ButterflyColors` (GPL-3), `gameR`
(GPL-3), `GRIScolors` (GPL-3), `tvthemes` (GPL-3), `ggsci` (GPL-3), ArtSciColor.
"Available via paletteer" does not relicense: paletteer inherits each package's license.

Naming a work/film/place/species is nominative use and fine on its own; the blocker for
franchise packs is the missing data license.

## Notes
- Names are stored verbatim (proper nouns), not translated.
- Dedup keeps the best record (license → provenance → metadata) and records the
  rest as `aliases`, so re-exports / name variants ("Starry Night" vs
  "The Starry Night") collapse to one palette.
- This folder is the only manual step; everything downstream is generated.
