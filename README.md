# Indiana Bridge 3D

[Open the hosted application](https://indiana-bridge-3d.plumibex3.chatgpt.site) (owner's ChatGPT sign-in required). The hosted edition retains the model explorer, source drawings, database exports and native FEM calculations. See [hosting and release instructions](docs/deployment.md).

**Static viewer (GitHub Pages):** https://youngbrain85.github.io/indiana-bridge-3d/ — a read-only build of the full workspace (3D models, components, drawings, map, exports and precomputed FEM baseline runs). New FEM calculations require the local app. See [GitHub Pages viewer](docs/deployment.md#github-pages-static-viewer).

A local bridge review workspace combining 3D models, a component database, source drawings and an Indiana road map. The interface, component descriptions and modeling notes are in English.

![Indiana Bridge 3D workspace](docs/images/workspace.png)

## Included collection

- **21 crossing records**, **6,622 components** and **248 source groups**.
- **21 primary plan sets or review binders / 984 PDF pages**, with **11,728 component-to-page links**.
- **9,499 dimensional attributes** and **137 detail-coverage entries**.
- Bundled GLB models, PDF drawings, English model manifests and map boundaries.

The collection includes Beechwood Road, 21st Street over I-465, US 421 over South Fork Wildcat Creek, US 52 over Mud Creek, SR 58 over White Creek, SR 159 over Branch Spencer Creek, and three SR 62 crossings: CSX Railroad, Tekoppel Avenue and Carpentier Creek.

The **3D workspace shows sixteen crossings**, with completed exterior models first. A fresh visit opens the **Indiana collection map**; **Beechwood Road Bridge**, currently the only model with complete exterior coverage, is first in the list. Bridge links (`#bridge/<id>`) still open a workspace directly. The five older partial SR-series models are **map only**: their locations and basic attributes remain visible, and all existing models, drawings and component records remain stored. Their old 3D links open the corresponding map location.

**SR 44 over Mud Creek** is a new whole three-span reconstruction with 383 selectable components. Its workspace includes the 2018 rehabilitation design: seven continuous steel beam lines, 28 bearings, 48 channel diaphragms, 14 field splices, both wall piers and approach slabs. It remains **more detail needed**, including reconciliation of some retained-seat/haunch levels, approach steel guardrail and drainage. See [model scope and verification](docs/sr44-mud.md). The later 2026 overlay project is kept as a reference, not mixed into the modeled state.

Ownership and maintenance information is shown only where present in the sources. The SR 62 railroad/NBI association is provisional. See [source provenance](data/sources.json) and the in-app coverage notes.

**Four additional whole crossings** are now available: SR 8 over Yellow River, SR 1 over Wabash River, US 50 eastbound over Tanners Creek, and Minnich Road NB/SB over I-469. They add **1,166 selectable objects**, with distinct steel, arch and Bulb-T structural forms. All remain amber because exterior details and some retained support geometry are incomplete. Minnich Road represents a **proposed 2026 rehabilitation**, not completed work. See [source states, limitations and reproduction](docs/additional-crossings-20261015.md).

**Fletcher Avenue over I-65 / I-70 and SR 10 over I-65** add another **691 selectable objects** across two and four spans. Fletcher combines a proposed 2026 deck with retained haunched plate girders and a solid wall pier. SR 10 retains the widened nine-beam structure and integral ends, with proposed 2026 approaches. Both remain amber. Their source PDFs are indexed review binders, with original documents retained separately. See [model states, sources and remaining details](docs/fletcher-sr10-models.md).

**All twelve researched October/November 2026 candidates have now been processed.** The final five additions are US 35 / Deer Creek, US 224 / Eight Mile Creek, Virginia Avenue, SR 44 / Branch of Little Blue River and SR 1 / Six Mile Creek. They add 370 selectable components. Six Mile is an explicitly hypothetical structural scaffold around the source-confirmed deck envelope; the other four are drawing-based exterior reconstructions with incomplete details. See [collection completion and FEM scope](docs/collection-completion.md).

**FEM is available in all sixteen workspaces.** Fourteen new analytical models add 28 baseline pressure cases. Wabash analyzes four arch barrels; Wildcat analyzes the main truss and its complete main-deck footprint. Other analytical models include applicable deck/girder/support components. Every result retains assumptions and source/solver hashes. Open [the local results report](http://127.0.0.1:8766/collection-status) after starting the app.

## Run locally

Requires Python 3.9 or newer. Node.js and API keys are **not** required to run the bundled app.

```sh
git clone https://github.com/youngbrain85/indiana-bridge-3d.git
cd indiana-bridge-3d
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```sh
# macOS / Linux
source .venv/bin/activate
```

Then install the Python dependency and start the server:

```sh
python -m pip install -r requirements.txt
python server.py
```

Open **http://127.0.0.1:8766/**. On first launch, the server builds the SQLite database from the bundled registry and validates all model-to-component and drawing-page relationships. Keep the server running while using the app.

On Windows, after installing dependencies, `Start Bridge Manager.cmd` can launch the app in the background. It prefers the repository's `.venv`. An alternate port is available with `python server.py --port 8767`.

The application binds to localhost. It is a local viewer, not an authenticated multi-user hosting service. Public GitHub source availability does not deploy a hosted web app.

## Workspace

- **Layout:** the same frame as the Changwon bridge inspection dashboard. A **side bar** holds the brand, the sections (**Overview**, **3D models**, **Inspection app**) and the workspace bridges grouped by structure (steel girder, concrete girder, concrete slab, arch and truss) with their status and component count; a slim **top bar** holds the bridge search and **Export**. The **Overview** (first screen) shows the collection figures, the Indiana map card beside the bridge list, and three featured 3D models; **3D models** (`#models`) is a gallery of every workspace by structure. A **bridge workspace** opens with its name, status and four modes as tabs: **Model**, **Drawings**, **Analysis** and **Inspection data**. The left panel is always the component tree and the right panel always describes the current selection, so a selection carries across modes.
- **Model:** 3D view with camera presets, fit, deck opacity and a longitudinal section on one toolbar over the canvas; the right panel has **Details** and **Coverage** tabs.
- **Realistic view and terrain:** components render with surface properties by material (concrete, steel, elastomer, asphalt), image-based lighting and soft shadows. An **illustrative terrain** is generated from the model's own parts by `terrain.js`; it is **not survey data** and says so on screen. The valley floor runs through the support bases (footing tops, column, wall and cap bottoms). Approach embankments carry the road from the outer edge of the approach slabs (traced every 5 cm, so square, skewed and stepped slab ends are followed), with the slab's crown and grade, and fall at 1:2; next to a road the ground never falls steeper than 1:1.5, and where that meets a crossed road or the opening under the bridge one even slope joins them. The ground stays under the superstructure, bearings and rails, sits on the undersides of approach slabs, sleepers and riprap, buries footings and post ends, and keeps abutment fronts, wing walls and arch openings clear. A waterway gets a channel under the widest opening; a road crossing gets a level road under each long opening, set from the drawn minimum vertical clearance where the manifest's `site` entry gives one (Virginia Avenue and Fletcher Avenue). The grid follows the abutment skew, with extra lines at wall faces and slab edges and a finer grid over splayed wings, so a step at a wall stays inside the wall. MSE side walls that run to the end of the model carry on past it with the road (they are longer than the model), so the embankment stays behind them, and a berm between an end wall and the cap behind it stays at the wall's coping. Bearings on a seat and drain drops that reach the ground do not pull down the fill behind an abutment or wing. The **Terrain** button or `T` hides it; the choice is remembered. On software WebGL (no GPU driver, as in some remote desktops and VMs) image-based lighting and shadows switch off automatically so the view stays responsive.
- **Textured display models:** every workspace bridge also has `model_render.glb`, built with Blender. It adds tileable concrete and steel textures, normal maps and ambient occlusion baked from the whole assembly, and is meshopt-compressed (45 MiB for all 16). It has the same meshes and triangles as `model.glb`, with positions stored to within about 1 mm. `model.glb` stays the source for the register, FEM and downloads. The viewer shows the display copy when present and falls back to the plain model otherwise. See [textured display models](docs/rendering.md).
- **Component tree:** initially collapsed Deck, Primary structure, Substructure, Bearings and Accessories categories. Expand them to reach source groups, specified locations and individual components.
- **3D filters:** category buttons affect both actual mesh visibility and the tree. Group isolation includes every descendant, including members outside a search result.
- **Details:** component dimensions, modeling basis, assumptions and drawing page links. Selection actions are located here.
- **Drawings:** a sheet viewer with a page list (thumbnails and the number of linked components per page), page navigation, actual-size zoom and the original PDF. The right panel shows the printed sheet number and every modeled component that cites the page; **Show these in 3D** isolates them. Page buttons elsewhere open this mode and offer a way back.
- **Analysis:** the panel puts the load case and **Run** on top, then the displayed result: peak stress and displacement, the colour field, deformation and member family, and the members with the largest stress. Load and support settings, results by member family, numerical checks and downloads, and the evidence ledger are folded underneath. Leaving Analysis takes the result colours off the model; they return when Analysis opens again.
- **Inspection data:** the defects of the chosen inspection (number, element, defect, condition state, quantity, location, sheet, photos) and each element's AASHTO condition-state quantities, from the inspection app's records on this device. Selecting a row shows the defect's measurements and photos in the right panel; **Show in 3D** opens the model at that defect. Bridges without inspection sheets say so. The component register stays available as **Export → Component register (CSV)**.
- **Returning to Model** restores the camera view you left, whichever mode you went to.
- **Collection map:** county boundaries, road layer, bridge markers and model-detail status. Green means exterior detail coverage is complete within the stated scope; amber means additional detail is needed; grey marks map-only records. These are **not structural condition ratings**.
- **Phones and tablets:** below 900px the side bar slides in from the menu button and the brand mark in the top bar returns to the Overview; in a workspace the 3D view (or the drawing sheet) stays at the top and one row of tabs switches the panel under it.
- **Links and keys:** every mode has a link, e.g. `#bridge/beechwood/drawings/42` or `#bridge/beechwood/inspection` (older `/data` links open Inspection data). Keys: `/` search, `1`–`4` modes, `F` fit the model, `←`/`→` previous/next drawing page, `Esc` clear the selection. The app always uses its light deep-navy palette, whatever the system theme.
- **Collection FEM:** 12 bridge-specific beam/slab ledgers plus dedicated arch and truss models; editable assumed inputs, full/half-pressure cases, actual FE meshes and saved JSON/CSV. [Scopes, reproduction and limitations](docs/collection-completion.md).
- **Assumed-input FEM demonstration (Minnich Road):** 197 mapped components with editable hypothetical materials, bearings, column diameter and support bases; real frame/shell solves, pressure scenarios, saved results and explicit uncertainty. [Method and limits](docs/minnich-fem-demo.md).
- **Whole-bridge FEM (Beechwood):** 72 connected structural components, beam/shell stress and displacement, explicit bearings/foundations, staged prestress scenarios, sensitivity, actual FE mesh, convergence warnings and JSON/CSV results. See [setup, material evidence and limitations](docs/fem.md). The optional solver requires a separate Python 3.12 environment; no AI API key is needed.
- **Inspection (pilot, Beechwood):** **Inspect** opens the inspection app. Inspectors draw defects on 10 inspection sheets generated from the model (deck top and underside, girder faces, bents, end bents, barriers), pick AASHTO MBEI defects from menus, get a suggested condition state from their measurements and a quantity from the sketch, and add photos. The app works offline (saved in the browser, with JSON backups) and syncs to an optional Supabase project. In the 3D workspace each recorded defect is placed on its member by default; **Defects** (`D`) hides or shows them. See [inspection app](docs/inspection.md).
- **Exports:** the **Export** menu in the top bar offers the GLB model, the component CSV and the current SQLite database.
- **UI review:** visit `/review` to annotate a reference screenshot, add numbered notes and export PNG or JSON. Notes are stored only in the browser.

The models and drawings work offline. The USGS road layer requires internet access and reports its connection status independently.

## Data and limitations

The app presents existing models; it does not generate geometry or invent inspections, defects, sensor readings or maintenance records. Some source sets are preliminary designs or general-arrangement extracts. Fabrication details, final site values and internal reinforcement may be unavailable or outside scope.

The English release translates metadata while preserving numeric values, stable component IDs, geometric assets and source plan bytes. Each model keeps its original assumptions, approximations and missing-detail notes. Individual component volumes can overlap and are not quantity takeoffs.

Original PDF and GLB hashes are recorded in [data/sources.json](data/sources.json). Older source links are inherited from the collection; later additions retain individual document provenance. Compiled review binders are identified as such, with original source files, hashes and page offsets preserved separately. Third-party plan documents retain their original notices and attribution.

## Repository layout

```text
server.py                 Local HTTP service and bounded analysis API
import_data.py            Validated, repeatable SQLite importer
schema.sql                Database schema
data/registry.json        Portable bridge registry
data/bridges/<id>/         Model, manifest, plan PDF, preview and optional textured display model
data/sources.json          Plan URLs and asset hashes
web/                      English frontend, bundled viewer and the inspection page
viewer.js                 Three.js viewer source
terrain.js                Illustrative site terrain fitted to the model's parts (used by the viewer)
inspect/                  Inspection app source: AASHTO catalogue, sheet geometry, storage, sync, UI
supabase/schema.sql       Optional cloud store for inspections (tables, row-level security, photo bucket)
fem/                      Material ledger, optional solver and analysis job service
scripts/                  Model builders, static-site export and the Blender display-model builder
docs/                     Architecture and verification notes
```

The connected FEM model is a gross elastic research idealization. Retained prestress and foundation restraints are assumptions; local wall peaks remain mesh-sensitive. It is not a local solid stress analysis or load rating. Drawing-confirmed column/foundation spacing was corrected from 17.5 ft to 22 ft in the actual GLB and DB; see [the geometry correction record](docs/model-corrections.md).

Runtime files are generated locally and excluded from Git: `data/bridges.sqlite3`, `data/assets/`, PDF preview caches, logs, process IDs and test screenshots. The database can be rebuilt with `python import_data.py` or downloaded from the app. Back up the repository and any locally added source assets together.

## Add or update a bridge

1. Add `model.glb`, `model_manifest.json`, `drawings.pdf` and optionally `preview.png` under `data/bridges/<new-id>/`.
   Build the model in the collection frame: X increasing station, **+Y to the left looking up-station**, Z up, and
   `skew_deg > 0` for a left ("Lt.") skew. A generator using `scripts/bridge_geometry.Model` declares the plan
   orientation with `Model.orient()` (the compass direction of increasing station, read from the plan and its north
   arrow); `save()` checks it and writes the manifest's `orientation` record. Add the bridge to
   `scripts/record_orientation.py` and run `python scripts/record_orientation.py --check`. See
   [the handedness rule](docs/model-corrections.md#4-handedness-rule-november-2026).
2. Use a unique lowercase registry ID. GLB mesh names and manifest part IDs must match one-to-one. Each component must have a valid source layer and any PDF page references must be one-based and within the plan set.
3. Add an entry in `data/registry.json`, following an existing record. Model and thumbnail paths are relative to the registry directory; `source_pdf` is relative to the manifest. Supply actual location provenance and a justified detail status.
4. Preserve modeling assumptions, limitations and source citations in the manifest. Update `source_sha256` when the source PDF changes.
5. Build the textured display model with `python scripts/blender_render_model.py <new-id>` (needs `npm ci` and `requirements-render.txt`) and add `"render_glb": "bridges/<new-id>/model_render.glb"` to the model entry. Rebuild it whenever `model.glb` changes; a stale one is ignored on import. See [textured display models](docs/rendering.md).
6. Run `python import_data.py`, then refresh the app. Import validates all sources before changing the current catalog. Repeated imports do not duplicate components.

An optional ignored `source_overrides.json` can point to private local source PDFs. Do not commit it. Existing bridges omitted from a partial import are retained; deletion is not automated.

Set a bridge's `workspace_enabled` field to `false` for map-only presentation, or `true` to include it in the 3D workspace (the default for new records). The flag is a presentation choice, independent of span count, ownership or model-detail status. Restarting the server synchronizes these settings into SQLite and upgrades older databases without deleting records; importing also applies the settings. Eligible bridges are sorted by complete exterior coverage first, retaining registry/import order within each status.

## Development and tests

Node.js is needed only to rebuild the bundled viewer or run browser tests:

```sh
npm ci
npm run build
python test_manager.py
npx playwright install chromium
```

With `python server.py` running in another terminal:

```sh
npm run test:browser
# With the optional FEM solver installed:
node test_fem_browser.cjs
```

`npm run build` also runs `scripts/check_render_models.mjs`, which compares every textured display model with its source model triangle by triangle.

Terrain: `node --test test_terrain.mjs` (no server needed) plans the illustrative terrain on real models and checks that the superstructure stays clear, approach slabs bear on the ground, crossed roads are clear and keep a drawn clearance, columns do not hang, MSE side walls hold the approach fill, berms stay at the coping and drain outlets daylight.

Inspection app: `node --test test_inspection_rules.mjs` (no server needed) and, with the server running, `node test_inspection_browser.cjs`. Rebuild inspection sheets with `python scripts/build_inspection_sheets.py beechwood` (needs `requirements-sheets.txt`) whenever `model.glb` changes.

Set `BRIDGE_TEST_URL` to test another port. Set `BROWSER_EXECUTABLE` to use an installed Chromium/Edge binary instead of Playwright's browser.

Backend checks cover repeat imports, integrity, stable IDs, all registered bridge APIs, presentation migration, complete-first ordering, source pages, exports, byte ranges and path restrictions. Browser checks load all eleven workspace models, verify map-only routing for all five SR records, and exercise isolation, search, selection, drawings, opacity, sectioning, mobile layouts and rapid navigation. See [verification notes](docs/verification.md).

## Dependencies and attribution

Three.js 0.180.0, Leaflet 1.9.4, PyMuPDF, SQLite, US Census boundary data and the USGS National Map road service. See [third-party notices](THIRD_PARTY_NOTICES.md).
