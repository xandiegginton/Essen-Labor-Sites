# Arbeit & Unterkunft — Essen
### Interactive Research Map · v2

Institut für Kultur- und Sozialanthropologie, Universität Wien  
Research focus: Zwangsarbeit, DP-Lager, Arbeiterwohnheime, Flüchtlingsunterkünfte — Essen / Ruhrgebiet

---

## File structure

```
index.html          ← the entire map application
images/             ← put photograph/document image files here
  site1_photo1.jpg
  site1_photo2.jpg
  ...
README.md
```

---

## Adding a site

All site data lives in the `SITES` array near the top of `index.html`. Copy-paste an existing entry and edit the fields.

### Full field reference

```js
{
  id: 6,                        // unique integer, increment from last

  name: "Lager Beispiel",       // full site name
  address: "Straße, Stadtteil", // human-readable address
  lat: 51.4600,                 // decimal latitude  (from OSM or Geoportal)
  lng: 6.9800,                  // decimal longitude

  anchor: false,                // true only for AKL Humboldtstr. and Schwarze Poth
  anchorType: null,             // "humboldtstr" | "schwarzepoth" | null

  // Which historical phases this site belongs to (can be multiple)
  phases: ["zwang", "arbeit"],  // any combination of the four keys below

  // Year ranges for timeline slider — null if phase doesn't apply
  phase_years: {
    zwang:  [1943, 1945],       // [start_year, end_year]
    dp:     null,
    arbeit: [1958, 1972],
    flucht: null
  },

  // Narrative text shown per phase in the detail panel
  // Set to null for phases that don't apply to this site
  phase_notes: {
    zwang:  "Description of wartime use...",
    dp:     null,
    arbeit: "Description of postwar Gastarbeiter housing use...",
    flucht: null
  },

  sources: "Krupp-Archiv WA 41; ITS Bad Arolsen; Stadtarchiv Essen",
  research_notes: "Internal caveats about data quality, verification status, etc.",

  // Photos — place files in the /images/ folder
  // Leave as [] if no images yet
  images: [
    { file: "beispiel_1945.jpg", caption: "Aerial photograph, 1945. Source: Stadtarchiv Essen." },
    { file: "beispiel_1962.jpg", caption: "Arbeiterwohnheim, ca. 1962. Source: Krupp-Archiv." }
  ]
}
```

---

## Phase keys

| Key | German label | Period | Color |
|---|---|---|---|
| `zwang` | Zwangsarbeitslager | 1939–1945 | Red |
| `dp` | DP-Lager | 1945–early 1950s | Amber |
| `arbeit` | Arbeiterwohnheim | 1950s–1970s | Green |
| `flucht` | Flüchtlingsunterkunft | 1990s–present | Blue |

A site can have **any combination** of phases. The marker will display the primary phase color with small dots for additional phases.

---

## Adding photographs

1. Place image files in the `/images/` folder alongside `index.html`
2. Add entries to the site's `images` array:
   ```js
   images: [
     { file: "humboldtstr_1944.jpg", caption: "Barracks interior, 1944. Source: ITS Bad Arolsen." }
   ]
   ```
3. Images appear as a horizontal scrolling thumbnail strip in the detail panel. Click any thumbnail to enlarge.

Recommended: JPEG, max ~1.5MB per file. Filenames should not contain spaces (use underscores).

---

## Getting coordinates

**From OpenStreetMap:**
1. Go to openstreetmap.org, navigate to the location
2. Right-click → "Show address" — coordinates appear in the URL as `#map=zoom/lat/lng`

**From the Essen Geoportal (geoportal.essen.de/histverein/hipo/):**
- Coordinates may be in EPSG:25832 (German grid). Convert at epsg.io/transform
- Select: from EPSG:25832 → to EPSG:4326 (WGS84)

**For precision:**
- Cross-reference coordinates against 1:5000 Stadtplan 1943 and postwar aerial photography
- QGIS can georeference scanned historical maps if needed

---

## Timeline slider

The timeline slider filters site visibility by year. Enable it with the "Timeline off/on" button. A site is shown at a given year if it was active in **any** of its phases during that year.

Anchor sites (Humboldtstraße and Schwarze Poth) are **always visible** regardless of timeline position or checkbox filters.

---

## Renaming phases

To update the German terminology once it's finalized with Prof. Çağlar, edit the `PHASES` object near the top of the `<script>` block:

```js
const PHASES = {
  zwang:  { label: "Zwangsarbeitslager", ... },
  dp:     { label: "DP-Lager", ... },
  arbeit: { label: "Arbeiterwohnheim", ... },
  flucht: { label: "Flüchtlingsunterkunft", ... }
};
```

The keys (`zwang`, `dp`, `arbeit`, `flucht`) never need to change — only the `label` values.

---

## GitHub Pages deployment

1. Create a GitHub repository (e.g. `essen-lager-map`)
2. Upload `index.html`, `README.md`, and the `images/` folder
3. Settings → Pages → Source: main branch / root
4. Your map will be live at `https://yourname.github.io/essen-lager-map`

---

## Data status

All current entries are **placeholders** based on secondary literature. Coordinates are approximate. Postwar phase assignments are hypotheses, not confirmed findings. Do not cite as established fact until archival verification is complete.

Priority archival targets:
- Historisches Archiv Krupp (WA 41 series)
- ITS Digital Archive, Bad Arolsen
- Stadtarchiv Essen (Best. 45; Wohnungsamt records)
- UNRRA / IRO records (for DP phase)
- DoMiT, Dortmund (oral history, Gastarbeiter period)
