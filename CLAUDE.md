# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this is

A single-page, client-side weekly schedule board for the PRY team (design/production
studio). The entire application — markup, CSS, and JS — lives in one file:

- `index.html` — the whole app (~2,000 lines). No build step, no dependencies, no
  package.json, no test suite. It is meant to be opened directly in a browser or
  served as a static file (e.g. GitHub Pages).

There is no other source code in this repo. Do not introduce a build toolchain,
bundler, or framework unless the user explicitly asks for one — the project is
deliberately a single deployable HTML file.

## Domain

The board displays a recurring 7-day (Mon–Sun) weekly schedule for a small team:

- **Members**: `shuto`, `issei`, `zastin` (plus the pseudo-member `all`)
- **Floors/locations**: `cabinet` (5F CABINET), `atelier` (5F ATELIER), `studio`
  (4F STUDIO), `remote`, `fieldwork`
- **Task categories**: `design` (個人ワーク), `board` (ボードワーク), `pry`
  (デザイン), `mtg` (デザインMTG), `uni` (UNI撮影), `yt` (PRY撮影), `live`
  (LIVE/販売), `notify` (配信・告知), `field` (動画納品), `fw` (フィールドワーク),
  `off` (非稼働), `rest` (休憩)

Each category has a dedicated CSS color pair (`--<cat>` / `--<cat>-dim`) defined in
`:root` and a matching `.ev-<cat>` / `.ftag-<cat>` class. If you add a new category,
update all three places: the CSS variables, the `.ev-*`/`.ftag-*` rules, the
`<select id="ed-cat">` options in the modal, and the `ALL_TASKS` JS array.

## Architecture (all inside `index.html`)

### Data model

- `DEFAULT_EVS`: a hardcoded array of 7 arrays (one per weekday, Mon=0..Sun=6),
  each containing event objects. This is the "factory default" schedule baked
  into the file.
- Event object shape:
  ```js
  {
    s: 9.5,           // start time, decimal hours (9.5 = 09:30)
    e: 15,             // end time, decimal hours
    t: "アイテム管理", // title
    u: "",              // note/subtitle
    c: "pry",           // category key (see above)
    w: ["shuto"],       // assigned members, or ["all"]
    p: "atelier",        // place/floor key
    _col: 0, _tc: 2,      // computed layout fields (column index / total columns
                            // for overlapping events) — recalculated by layoutDay(),
                            // do not hand-edit meaningfully
    ord: 1                // optional manual ordering hint used to break ties
                            // between overlapping events (swap via drag)
  }
  ```
- `evs` (module-level `let`) is the live, mutable working copy, seeded from
  (in priority order): a `?share=` URL param, `localStorage[LS_KEY]`
  (`LS_KEY = 'pry-schedule-v19'`), or `deepClone(DEFAULT_EVS)`.

### Rendering pipeline

- `render()` rebuilds the entire `#timetable` grid from `evs` on every change
  (no virtual DOM / diffing — it's a full re-render).
- `layoutDay(dayEvs)` computes `_col`/`_tc` per day so overlapping events are
  laid out side-by-side (a simple greedy interval-column packing, tie-broken by
  `ord`).
- `mkEvent()` creates the absolutely-positioned `.ev` block for one event
  (`top`/`height` derived from `s`/`e` at `PX = 38px` per hour, `SH=8`/`EH=24`
  business hours window).
- Filtering: `getVisible(di)` applies the three filter-bar toggle sets
  (`activeMembers`, `activeFloors`, `activeTasks`) plus an unused
  `PAGE_FILTER` hook (currently always `null` — appears to be scaffolding for
  a per-member page variant that isn't wired up).

### Interaction

- Click-drag on empty day space creates a new event (mousedown → drag to set
  duration → opens the edit modal on mouseup).
- Drag an event to move it (across days too); a small horizontal-only drag
  (`|dx| > 30px` with no vertical/day change) instead **swaps `ord`** with an
  overlapping sibling to reorder side-by-side events.
- Drag the bottom edge (`.resize-handle`) to resize (change `e`).
- Double-click (or a quick click with no drag) opens the edit modal
  (`openModal`) for title/note/time/day/category/place/assignees.
- All mutations funnel through `saveData()` (writes `evs` to
  `localStorage[LS_KEY]`) followed by `render()`.

### Persistence & "sharing" (no backend)

- **LocalStorage** (`pry-schedule-v19` key) is the primary persistence — this
  means edits made in one browser are invisible elsewhere until explicitly
  published.
- **"保存" (`overwriteDefault`)**: snapshots current `evs` into
  `localStorage[LS_KEY + '-saved']`, which is what "リセット" (`resetData`)
  restores to. This is a *local* undo checkpoint, not a publish.
- **"📥 上書き保存" (`saveAsHtml`)**: the real publish path. It fetches the
  currently-served `index.html`, regex-replaces the `const DEFAULT_EVS = [...]`
  literal with the current in-memory `evs`, then PUTs the new file content to
  `https://api.github.com/repos/shuto-gif/<repo>/contents/index.html` using a
  GitHub Personal Access Token. The PAT is requested via `prompt()` on first
  use and cached in `localStorage['gh-pat']` thereafter (**stored in
  plaintext in the browser** — be aware of this when touching this code path).
  This is why the git log is full of commits titled
  "スケジュール更新（ブラウザ直接保存）" — those are made by end users
  clicking this button in the browser, not by developers. Because it relies
  on a literal regex match of `const DEFAULT_EVS = [\s\S]*?\n];`, any manual
  edit to `index.html` **must keep that exact declaration format** (the
  `];` on its own line) or the in-browser save feature will silently break.
- **"🔗 共有リンク" (`shareSchedule`)**: base64url-encodes the current `evs`
  into a `?share=` query param on a hardcoded URL:
  `https://shuto-gif.github.io/pry-schedule/?share=...`. Note this points at
  a *different, unversioned* repo name (`pry-schedule`, not
  `pry-schedule-v19`) — likely leftover from an earlier version and probably
  wrong for this repo; flag it to the user rather than silently
  "fixing" it, since the actual GitHub Pages target may be intentional.

## Conventions to follow when editing

- Keep everything in `index.html`. Don't split into separate `.js`/`.css`
  files or add a package manager unless asked.
- Time values are decimal hours (`9.5` = 9:30), snapped to 15-minute
  increments (`SNAP = 0.25`). Use `fmt()`/`timeToH()`/`hToTime()` helpers
  rather than hand-rolling time math.
- Day indices are `0 = Monday … 6 = Sunday` (see `DAY_NAMES` /
  `dayMeta`), **not** JS's native `Date.getDay()` order (which is
  Sun-first) — don't mix the two up.
- UI text and commit messages in this project are Japanese; match that
  tone/language for any user-facing strings you add.
- If you change the `DEFAULT_EVS` schema (add/rename a field), update every
  place that reads/writes event objects: `mkEvent`, `layoutDay`,
  `saveEvent`, `openModal`, `getOverlaps`, and the `loadData()` migration
  shim (which currently backfills missing `w`/`p` and rewrites the legacy
  `p:'online'` to `p:'remote'` — follow that pattern for future migrations
  of old localStorage/share-link data).
- There's no linter/formatter/test runner configured. Validate changes by
  opening `index.html` in a browser (or a local static server) and
  exercising the flow manually: add/edit/drag/resize an event, toggle
  filters, and check the browser console for errors.

## Development workflow

- No install step. To preview: open `index.html` directly, or serve the
  directory with any static file server (e.g. `python3 -m http.server`) and
  visit it — a server is only needed if you want `fetch()`-based features
  (like "上書き保存") to work against `location.href`.
- There is no CI configured in this repo (`.github/workflows` does not
  exist). Don't assume automated checks run on push.
- Git history is dominated by auto-generated end-user save commits
  (Japanese message "スケジュール更新（ブラウザ直接保存）" from
  `saveAsHtml()`). When you commit code/structural changes as an AI
  assistant, write a normal descriptive commit message instead of reusing
  that string, so human-authored and app-authored commits stay
  distinguishable in `git log`.
