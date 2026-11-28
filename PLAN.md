# Hayate implementation plan

Scope: README roadmap phases 1, 2, 3, 5, 6. Phase 4 (elevation) is excluded; Phase 3 leaves one cost hook for it. Phase 7 is out of scope.
Target dataset: `osm-data/ghent.osm.pbf` only. Belgium scale, bbox clipping and osmium pre-filtering are out of scope.

## How the agent works

- Implement one phase at a time, in order. After a phase: run its acceptance checks, `gofmt -l .` (must print nothing), `go vet ./...`, `go test ./...`, commit (one commit per phase, conventional message like `feat: graph build`), then **stop and wait for review**.
- Dependencies: Go stdlib plus `github.com/paulmach/osm` only. No CLI framework, no HTTP framework, no logging library.
- Go 1.27 (see `go.mod`). Module name `hayate`.
- Prefer the simplest thing that meets the acceptance checks. Mark deliberate simplifications with a `// ponytail:` comment naming the ceiling and the upgrade path (repo convention for deferred work).
- Do not touch the committed `explore` binary.
- Never store all node coordinates during parsing (see Phase 1).

## Decisions already made

| Topic | Decision |
|---|---|
| Layout | Flat packages at repo root next to `cmd/` |
| Graph storage | CSR arrays (struct of arrays), dense `int32` node indices |
| Snapping | Nearest **edge** with a virtual start/end node, uniform grid index (~100 m cells) |
| Failures | Clear error, non-zero exit, no fallback, no connected-component pruning |
| Heuristic | haversine * profile `MinFactor()` (admissible) |
| `bicycle=use_sidepath` | Heavy penalty in the cost function, edge is not removed |
| Access rules | Reuse `cmd/explore` logic as-is (see Known limits) |
| Elevation | Excluded, one hook in `edgeCost` |
| ETA | Fixed 18 km/h over route distance |
| Profiles | Compiled-in Go values, table below is a proposal for review |
| CLI output | GeoJSON written to a file via `--out` (default `route.geojson`) |
| Serve | `GET /route?from=lat,lon&to=lat,lon&profile=...` returns GeoJSON. No bundled viewer |
| Viewer | Static single HTML file, Leaflet from CDN, loads a GeoJSON file |
| Cache | `<pbf path>.graph.gob`, keyed by PBF size + mtime, gitignored |
| Tests | Table tests for tag logic, synthetic-graph A* tests, golden Ghent routes (skip if PBF missing), no committed fixtures |

## Decisions needed from you before handing this over

1. **Roundabouts.** `junction=roundabout` implies `oneway=yes` in OSM, and the ported logic ignores it, so routes may ride roundabouts backwards. Recommended: treat `junction=roundabout` as oneway=yes (with the usual cyclist exemption check). Default in this plan: **not applied** (as-is). Say "apply" to add it to Phase 1.
2. **Max snap distance.** You chose "clear error, no fallback". A point far outside Ghent would otherwise snap silently to the nearest Ghent edge. This plan hardcodes `MaxSnapM = 1000` as a constant (not a flag) and errors beyond it. Change or delete if unwanted.
3. **`.gitignore`.** Step 0 adds `osm-data/`, `*.gob`, `route.geojson`. It does not ignore the `explore` binary because you asked to leave it alone.

## Known limits (accepted, do not fix in this plan)

- `isBicycleAccessible` accepts `footway` and `pedestrian` without an explicit `bicycle=yes|designated|permissive`, because both are in `bikeHighwayTypes`. This is more lenient than the README prose. Kept as-is.
- Not handled: `oneway:bicycle=yes|-1`, implicit roundabout oneway (unless decision 1), turn restrictions, traffic signals, `maxspeed` in mph.
- README says "~324,900 directed edges". That number is `bikeWayNodeRefs - bikeWays`, i.e. **undirected segments**. Directed edges will be roughly 2x that minus oneway segments. Phase 1 checks use the right quantities.

## Package layout (target)

```
graph/    access.go build.go csr.go infer.go cache.go (+ _test.go)
route/    snap.go astar.go cost.go profile.go (+ _test.go)
geojson/  geojson.go
cmd/hayate/   main.go  (route, serve subcommands)
cmd/explore/  main.go  (now imports graph.IsBicycleAccessible etc.)
eda/      bike_eda.py bike_eda.png
viewer/   index.html
```

## Step 0 - repo prep (before Phase 1, same commit as Phase 1 is fine)

- `git mv bike_eda.py bike_eda.png eda/`; fix the usage docstring and the README Commands section to `eda/bike_eda.py`.
- Create `.gitignore`: `osm-data/`, `*.gob`, `route.geojson`, `.venv/`.
- Fill the `Commands` section of `CLAUDE.md` with real build/test/run commands as they appear (finish in each phase).

---

## Phase 1 - Graph construction

**Goal:** `graph.Build(pbfPath string) (*graph.Graph, error)`.

### Tag logic (`graph/access.go`)
- Move `isBicycleAccessible`, `bikeHighwayTypes`, `bicycleExemptFromOneway` from `cmd/explore/main.go` into `graph` as exported `IsBicycleAccessible`, `BikeHighwayTypes`, `ExemptFromOneway`. Logic unchanged. `cmd/explore` imports them and still compiles and runs.
- Table-driven tests covering: bicycle=no/private/restricted/yes/designated/permissive/destination, motorway/trunk, access=no with and without bicycle override, unknown highway, every `oneway:bicycle` and `cycleway=opposite*` variant.

### Two-pass parse (`graph/build.go`)
- Use `osmpbf.New(ctx, f, runtime.NumCPU())`.
- **Pass 1:** `scanner.SkipNodes = true`, `SkipRelations = true`. For each way with `highway` that passes `IsBicycleAccessible`, keep a compact record (node IDs, derived attributes below) and add node IDs to a `map[osm.NodeID]struct{}`. Reopen the file (or `Seek(0)`) for pass 2.
- **Pass 2:** `SkipWays = true`, `SkipRelations = true`. For nodes in the referenced set, store lat/lon. Build a dense index: sort the IDs, `int32` index = position. Drop the maps after the build.
- Every way node must resolve to coordinates. A way referencing a node missing from the file (clipped extracts do this) skips that segment and counts it in a build-stats `MissingNodes` counter.

### Edges
- For each way and each consecutive node pair (a, b), create segment a-b with length from haversine (metres, `float32`).
- Directions:
  - `oneway` in {yes, 1, true} and not exempt: forward only (a->b).
  - `oneway=-1` and not exempt: reverse only (b->a).
  - Exempt or no oneway: both directions.
- Per-edge attributes (all small enums or ints, defined in `graph/csr.go`):
  - `Highway` (enum of the types in `BikeHighwayTypes`)
  - `Surface` (enum: asphalt, concrete, paved_other, sett/cobblestone, gravel/compacted, unpaved_other, grass/dirt/sand, unknown-inferred)
  - `Cycleway` (enum: none, lane, track, shared_lane/busway, opposite-exempt) from `cycleway`, `cycleway:both|left|right`
  - `MaxSpeed` (`uint8` km/h, 0 never stored: always inferred if missing)
  - `Flags` bitset: `UseSidepath` (bicycle=use_sidepath)
- Inference (`graph/infer.go`), proposed defaults for review:
  - surface: cycleway, residential, living_street, unclassified, tertiary, secondary, primary, service -> asphalt; track -> gravel/compacted; path -> unpaved_other; footway, pedestrian -> paved_other. Explicit `surface` tag always wins, mapped to the enum, unknown values -> unpaved_other.
  - maxspeed: living_street 20, residential 30, service 20, cycleway/path/footway/pedestrian/track 15, unclassified 50, tertiary 50, secondary 60, primary 70. Numeric `maxspeed` tag wins; non-numeric -> inferred.

### CSR (`graph/csr.go`)
```go
type Graph struct {
    Lat, Lon  []float64 // per node
    Offsets   []int32   // len = nodes+1
    To        []int32   // per directed edge
    Dist      []float32 // metres
    Highway, Surface, Cycleway, MaxSpeed, Flags []uint8
}
func NewFromEdges(nodes []Node, edges []EdgeInput) *Graph // counting sort into CSR; Build uses it, tests use it
```
- All fields exported and gob-friendly (Phase 6 cache).
- Edge i belongs to node u iff `Offsets[u] <= i < Offsets[u+1]`.

### Acceptance checks (Ghent)
- Nodes referenced by bike ways: **301,995** (matches README).
- Undirected segments before direction expansion: **~324,900** (matches README).
- Directed edges: strictly between 1x and 2x the segment count, and equal to `2*segments - (oneway non-exempt segments)`; test asserts this identity on a synthetic input and prints the Ghent numbers.
- Build time printed; target a few seconds, report the number (README's "under 1 second" is a goal, update README with the measured figure).
- Synthetic tests: oneway matrix (yes, -1, exempt, none) produces exactly the expected directed edges; CSR round-trip (`NewFromEdges`) neighbours match input.
- `go run ./cmd/explore osm-data/ghent.osm.pbf` still works.

---

## Phase 2 - Basic routing (A*, distance only)

**Goal:** `route.Find(g *graph.Graph, from, to route.LatLon) (route.Route, error)`.

### Snapping (`route/snap.go`)
- Build a uniform grid over segment bounding boxes, cell size ~100 m (use a fixed degree step computed at Ghent's latitude; document that it is approximate). Index each undirected segment once (key on `min(u,v), max(u,v)`).
- Query: search the cell, then expand in rings until a segment is found and the ring distance exceeds the best distance. Project the point onto each candidate segment using a local equirectangular approximation (fine at city scale), keep the closest. Return `{U, V int32, T float64 (0..1 from U to V), Point LatLon, DistM}`.
- If `DistM > MaxSnapM` (1000 m): error `start point is 1.4 km from the nearest bike way`, naming which endpoint.
- Build the index once and keep it with the router state: `route.NewRouter(g)` returns a `*Router` holding graph + index, safe for concurrent `Find` calls (read-only after construction).

### Virtual nodes
- Overlay two extra nodes `S = N`, `E = N+1`, never written into the graph.
- Start on segment (u, v) at fraction t: `S -> v` with length `(1-t)*len` if edge u->v exists; `S -> u` with length `t*len` if edge v->u exists. End is symmetric: `u -> E` if u->v exists, `v -> E` if v->u exists.
- Neighbours function checks the overlay (a small map from real node to extra edges). If start and end snap to the same segment and the direct travel direction is allowed, also add `S -> E` directly.

### A* (`route/astar.go`)
- `container/heap` min-heap, per-query `[]float64` g-scores and `[]int32` parents sized N+2 (allocated per query; fine for Ghent and keeps `Find` concurrency-safe).
- Heuristic: haversine(node, target) * `minFactor` where `minFactor = 1.0` in this phase.
- Stale-entry skip on pop (compare popped g to best g).
- No path: error `no bike route between the two points`.
- Result: coordinates from S snapped point through node coords to E snapped point, `DistanceM`, `Cost` (equal to distance here).

### GeoJSON + minimal CLI
- `geojson` package: write a FeatureCollection with one LineString feature, **coordinates in [lon, lat] order**, properties `distance_m`, `cost`.
- `cmd/hayate/main.go`: `hayate route <lat,lon> <lat,lon> [--pbf path] [--out file]`. Defaults: pbf `osm-data/ghent.osm.pbf`, out `route.geojson`. Builds the graph each run in this phase (cache arrives in Phase 6). Parse flags so they work before **and** after the positionals (stdlib `flag` stops at the first positional: parse, take positionals, parse the remainder again).
- Coordinate parsing: `lat,lon` decimal degrees, no spaces, validate ranges, clear error.

### Acceptance checks
- Synthetic tests: known shortest path on a hand-built graph (including a case where a oneway forces a detour); virtual-node case on a single long segment; same-segment start/end both directions; unreachable pair returns the no-route error.
- Randomised test: A* distance equals a reference Dijkstra (test-file-only) on random synthetic graphs.
- Golden Ghent (skipped when the PBF is missing): Gravensteen (51.0572, 3.7207) to Gent-Sint-Pieters station (51.0358, 3.7107). Assert route length >= haversine distance and <= 2x, route starts/ends within 1 m of the snapped points, and A* equals Dijkstra on the pair. Also assert a point in Brussels (50.8466, 4.3528) fails with the snap-distance error.
- Open `route.geojson` in geojson.io and confirm visually; state the result in the review notes.

---

## Phase 3 - Cost function and profiles

**Goal:** routes that prefer comfort. `route.Find(g, from, to, profile)`.

- `route/cost.go`: a single `edgeCost(g, edgeIndex, p Profile) float64 = Dist * typeFactor * surfaceFactor * speedFactor`, plus the use_sidepath multiplier. **This is the only place costs are computed.** Leave a clearly marked comment where a future climb term (`ascent_m * climbFactor`, Phase 4) would be added; add no unused fields.
- Infra class for `typeFactor` derives from highway + cycleway attributes: dedicated (highway=cycleway or Cycleway=track), bike lane, low-traffic road (living_street/residential/unclassified/service), track, path, footway/pedestrian, tertiary, secondary, primary.
- `speedFactor` applies only to roads without dedicated infrastructure (not cycleway/track/lane/path/footway), from the edge `MaxSpeed`.
- Precompute `[]float32` cost per profile in `NewRouter` (3 x edges x 4 B is a few MB). Distance stays in `Dist`; result reports real `DistanceM` and weighted `Cost` separately.
- `Profile.MinFactor()` returns `min(type) * min(surface) * min(speed)` over the profile's tables; A* heuristic uses it. Test asserts `MinFactor() <= cost/dist` for every edge of the Ghent graph for every profile.

### Proposed profile tables (edit before handing over)

| Class / factor | comfort | balanced | fast |
|---|---|---|---|
| dedicated cycleway/track | 0.5 | 0.6 | 0.9 |
| bike lane | 0.7 | 0.8 | 0.95 |
| low-traffic road | 0.9 | 1.0 | 1.0 |
| footway/pedestrian | 1.6 | 1.8 | 2.5 |
| track | 1.1 | 1.2 | 1.4 |
| path | 1.2 | 1.3 | 1.6 |
| tertiary | 1.5 | 1.3 | 1.0 |
| secondary | 2.5 | 1.8 | 1.1 |
| primary | 4.0 | 2.0 | 1.2 |
| surface asphalt/concrete | 1.0 | 1.0 | 1.0 |
| surface paved_other | 1.1 | 1.1 | 1.05 |
| surface sett/cobblestone | 1.6 | 1.3 | 1.1 |
| surface gravel/compacted | 1.6 | 1.4 | 1.2 |
| surface unpaved_other | 1.8 | 1.6 | 1.4 |
| surface grass/dirt/sand | 2.5 | 1.8 | 1.6 |
| speed <= 30 | 1.0 | 1.0 | 1.0 |
| speed 31-50 | 1.3 | 1.15 | 1.0 |
| speed 51-70 | 1.8 | 1.4 | 1.05 |
| speed > 70 | 2.5 | 1.8 | 1.1 |
| use_sidepath multiplier | 3.0 | 3.0 | 3.0 |

### Acceptance checks
- Unit tests per factor lookup; `MinFactor` admissibility test above.
- Synthetic graph where `comfort` takes a longer cycleway and `fast` takes the shorter primary road.
- Golden Ghent pair from Phase 2: for each profile, `DistanceM >= haversine`, comfort distance >= fast distance is **not** asserted (not guaranteed). Print the three distances and costs in the review notes.
- A* equals Dijkstra on random synthetic graphs with randomly drawn factors for each profile.

---

## Phase 5 - Visualisation

(Phase 4 is skipped by decision.)

- Change `geojson` output to **one Feature per run of consecutive edges with the same infra class**, properties `infra`, `distance_m`; add a FeatureCollection foreign member `summary` with `distance_m`, `cost`, `profile`, `eta_min`. Still valid for geojson.io.
- `viewer/index.html`: single file, Leaflet 1.9.4 from a pinned CDN URL, OSM tile layer with attribution. Loads a GeoJSON through a file input and drag-and-drop (browsers block `fetch` of `file://`), plus an optional `?url=` parameter for HTTP-served files. Colours lines by `infra` with a small legend. Fits the map to the route bounds. No build step.
- Acceptance: write a golden Ghent route GeoJSON, open the viewer manually and confirm colours, legend and bounds; report in review notes. Unit-test the run-splitting.

---

## Phase 6 - CLI, cache, serve

- **Cache** (`graph/cache.go`): `graph.Load(pbfPath)` reads `<pbf>.graph.gob`. The file begins with a header `{Version int, PBFSize int64, PBFModUnixNano int64}`; on any mismatch or decode error rebuild with `Build` and rewrite the cache **atomically** (write to a temp file in the same directory, then `os.Rename`). `graph.CacheVersion` const is bumped whenever `Graph` changes. Print "using cached graph" / "building graph" to stderr.
- **CLI** final form: `hayate route <lat,lon> <lat,lon> [--profile comfort|fast|balanced] [--pbf path] [--out file]`. Default profile `balanced`. Summary to stderr: distance (km), ETA at fixed 18 km/h, profile, snap distances. Exit code 0 on success, 1 on any error (message to stderr, no stack trace). `hayate` with no or unknown subcommand prints usage, exit 2.
- **Serve:** `hayate serve [--addr :8080] [--pbf path]`. Loads the graph once via `graph.Load`, builds one `Router`, then `GET /route?from=lat,lon&to=lat,lon&profile=balanced` returns the Phase 5 GeoJSON (`Content-Type: application/geo+json`). Errors as JSON `{"error": "..."}`: 400 for missing/invalid params or unknown profile, 404 for snap-distance and no-route errors, 405 for non-GET. Use `net/http` with `ReadHeaderTimeout` set; graceful shutdown on SIGINT/SIGTERM. No auth, no CORS, no bundled viewer.
- Update README (measured numbers, Commands section, mark phases done) and `CLAUDE.md` Commands.

### Acceptance checks
- Cache round trip test: build, save, load, compare with `reflect.DeepEqual`; touching the PBF (mtime change) triggers a rebuild; corrupt cache triggers a rebuild.
- Second `hayate route` run on Ghent is measurably faster than the first; report both times.
- `httptest` tests: 200 with valid params, 400 for bad `from`, 400 for unknown profile, 404 for Brussels-in-Ghent, 405 for POST; plus a concurrency test with `-race` running many `Find` calls in parallel.
- Flag-interleaving test: flags before and after positionals produce identical results.
- `go test -race ./...` passes.

---

## Out of scope

Elevation (Phase 4, only the hook comment), user profiles (Phase 7), Belgium scale, bbox clipping, osmium pre-filtering, largest-connected-component pruning, intersection-only graph compression, turn restrictions, traffic signals, real-time traffic, multi-modal routing, a bundled web UI in `serve`.
