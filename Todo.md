# dartKDS — Todo

Living task tracker for the offline Kitchen Display System.
Mirrors product intent from `README.md`, `AGENTS.md`, and `docs/UI.md`.
Keep this file up to date after meaningful work lands.

## Status legend

- `[ ]` Not started
- `[~]` In progress
- `[x]` Done
- `[-]` Deliberately deferred

---

## Immediate next steps

1. [ ] **TV Mode for kitchen clients** — README marks it in progress. Dedicated layout for large displays / TVs (bigger type, fewer chrome controls, optional auto-bump timers).
2. [ ] **End-to-end Obtainium release check** — Confirm tagged release APKs (`arm64-v8a`, `armeabi-v7a`, `x86_64`) install and auto-update via Obtainium on a real device.
3. [ ] **Regression pass on phone-width intake** — Cart bottom sheet, filter row, and payment calculator on ~360px width after recent layout fixes.
4. [ ] **Sync multi-host edge cases** — Primary + backup host: failover, dual-write, and conflict behaviour under real LAN flakiness.

---

## Milestone 0 — Baseline & distribution

### 0.1 Repo & build
- [x] Flutter app scaffold (host + client roles)
- [x] Drift SQLite schema + codegen
- [x] `python build.py` (web UI + per-ABI APKs)
- [x] Web UI bundle into host APK (`assets/webui.bin`)
- [x] Launcher icons + adaptive icon
- [ ] CI workflow: analyze + test on PR; release APKs on `v*` tags
- [ ] Document required secrets / Obtainium install path for *this* fork (`ngbcoder/dartKDS`) if publishing separately from upstream

### 0.2 Docs
- [x] `AGENTS.md` (build, structure, conventions)
- [x] `docs/UI.md` (screen reference)
- [x] `docs/UI_Known_Issues.md` (prior bugs — currently all fixed)
- [x] This `Todo.md`
- [ ] Short CONTRIBUTING.md (issue → PR flow, how to run tests)

---

## Milestone 1 — Host (front-of-house)

### 1.1 Order intake
- [x] Menu search, category/tag filters, grid
- [x] Cart / summary panel (desktop side panel + phone bottom sheet)
- [x] Modifier dialog (required + optional + quantity)
- [x] One-touch add path
- [x] Payment calculator (cash received / change)
- [x] Send to kitchen + confetti / haptics
- [ ] Combo / meal deals UX polish (bundle pricing vs component tickets — verify end-to-end with multi-station routing)
- [ ] Offline queue indicator when no clients are connected (orders still stored, clearer FOH feedback)

### 1.2 History & recall
- [x] Active / Closed / All tabs
- [x] Status badges and totals
- [x] ADD ITEMS / EDIT recall into intake
- [ ] Filter/search history by guest name or order id
- [ ] Explicit void / cancel path distinct from kitchen complete

### 1.3 Stock
- [x] Tracked items list with severity borders
- [x] ±1, Zero, SET
- [x] Export low-stock shopping list
- [ ] Threshold configurable per item (not hard-coded ≤5)
- [ ] Optional 86 broadcast when stock hits zero

### 1.4 Library & config
- [x] Items / Stations / Modifiers / Backup tabs
- [x] Import / export library JSON
- [x] Clear library (danger zone)
- [ ] Bulk edit / reorder menu items
- [ ] Station color or icon for faster visual routing on clients

### 1.5 Settings & network
- [x] Connected clients list + reassign station
- [x] QR pairing code
- [x] Theme / 24h clock / keep screen on / confetti
- [x] Reset application
- [ ] Network diagnostics panel (discovered peers, last sync time, port in use)

---

## Milestone 2 — Client (kitchen display)

### 2.1 Ticket board
- [x] Real-time tickets over WebSocket
- [x] Station filtering / assignment
- [x] Bump / status progression
- [x] Scroll indication for tall tickets
- [x] High-contrast mode + text scale + volume
- [ ] **TV Mode** — large-display layout (see Immediate next steps)
- [ ] Optional auto-bump after configurable dwell time
- [ ] Ticket age coloring (e.g. green → amber → red by elapsed minutes)

### 2.2 Alerts & audio
- [x] Notification sound on new work
- [x] Kitchen broadcast receive path
- [ ] Per-station alert tones (optional)
- [ ] Visual-only mode (no audio) for quiet kitchens

### 2.3 Connection
- [x] QR scan + manual connect + re-scan
- [x] mDNS / UDP discovery
- [ ] Clearer reconnect UX when host restarts mid-service
- [ ] Remember last host and auto-reconnect on launch

---

## Milestone 3 — Sync, multi-host & resilience

### 3.1 Primary + backup host
- [x] Host roles: primary / backup
- [x] Sync engine (snapshot / apply change sets)
- [ ] Document and test failover behaviour
- [ ] UI indicator of who is primary and last successful sync

### 3.2 Data integrity
- [x] Local SQLite via Drift
- [x] Library backup / import
- [ ] Full system backup (library + order history + settings) as single export
- [ ] Automated schema migration notes for each version bump

---

## Milestone 4 — Analytics & ops

### 4.1 Sales charts
- [x] Basic sales / popularity views
- [x] Modifier frequency tracking
- [ ] Date-range picker and station filter
- [ ] Export chart data (CSV)

### 4.2 Kitchen ops
- [x] Kitchen broadcast dialog (all screens or one station)
- [ ] Canned broadcast templates (86, rush, closing)
- [ ] Optional acknowledge-from-client for critical alerts

---

## Milestone 5 — Quality & polish

### 5.1 Testing
- [x] Some host server / WebSocket tests (see `dev_dependencies` notes)
- [ ] Golden / layout tests for intake, history, and client board at phone + tablet widths
- [ ] Integration test: host sends order → client receives → bump → history updates

### 5.2 Performance
- [ ] Profile client board with 20+ open tickets
- [ ] Cap or virtualize ticket list if frame time degrades on low-end tablets

### 5.3 Accessibility
- [ ] Semantics labels on primary actions (send, bump, stock adjust)
- [ ] Larger minimum touch targets audit on phone layout

---

## Change log

- **Baseline:** App at v1.4.0 with host intake, history, stock, library, settings, client board, web UI bundle, discovery, and sync scaffold. Prior UI known issues documented as fixed in `docs/UI_Known_Issues.md`.
- **2026-12-16:** Added this `Todo.md` and linked Trello board [dartKDS](https://trello.com/b/qM090MpF/dartkds) for daily sync.
