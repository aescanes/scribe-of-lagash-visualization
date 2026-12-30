# Changelog

All notable changes to this project are documented in this file. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.1.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.1.1) - 2026-12-30

### Added
- README: a demo GIF at the top, in place of the first screenshot.
- README: a "Try it first" section with a link to download the demo vault, *Alice
  in Wonderland*, set up with all three Scribe of Lagash plugins.

### Changed
- README: reorganized so the demo, the main features and the installation steps
  come first. The intro is shorter, a new feature list follows the demo, and the
  series and support sections now come after the documentation.
- README: the explanation of what the plugin reads and writes has its own
  section, "How it works with your notes".
- README: "Thank you" is now called "Support", and its Ko-fi image uses an
  absolute URL so it also shows outside GitHub.
- README: the `Characters` example uses names from *Alice in Wonderland*, like
  the demo vault.

## [1.1.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.1.0) - 2026-10-24

### Added
- Settings: a "Support" section with a Ko-fi button for readers who want to
  support the plugin's development.
- Settings: a "Scribe of Lagash series" section, above "Support", with a link
  to the series website and to the community plugin pages of the other two
  plugins.
- README: the "Scribe of Lagash Plugins" section links to the series website.
- The column guide in the Story Outline file now lists the `Status` values and
  what each one means.

### Changed
- An existing Story Outline file gets its column guide below the table
  refreshed to the current text whenever the plugin reads it, so files made by
  an older version learn about new columns and values. The guide is replaced
  from its `## Filling in the outline` heading to the end of the file; delete
  the heading to opt out.

## [1.0.4](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.0.4) - 2026-10-19

### Changed
- README: the "Scribe of Lagash Plugins" and Installation sections now match
  across the three plugins. The series list includes Focus, and the intro states
  that each plugin works on its own, none requires another, and they work best
  together.

## [1.0.3](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.0.3) - 2026-10-17

### Changed
- Resize `Buy me a coffee` image and change link documenatation.

## [1.0.2](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.0.2) - 2026-10-16

### Added
- New assets folder to include images that aren't part of the documentation.

## [1.0.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.0.1) - 2026-10-16

### Changed
- **Plugin description** (`manifest.json`, `package.json`) now covers the
  Characters, Locations and Chronological views, the Story Outline and the Plot
  matrix. The README intro states the plugin's two goals up front: visualize
  what you have written and plot what comes next.

## [1.0.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/1.0.0) - 2026-10-16

### Removed
- **The Story Outline's `Folder` column.** A row's folder is now always
  `<Act label> <Act>` (or none). A leftover `Folder` column in an existing
  outline is ignored. "Generate outline from notes" no longer writes it.

### Added
- **Plot matrix view** for the StoryLines tab: the Story Outline as a matrix of big
  squares, one row per outline row (Act / Chapter / Scene, Line, Synopsis,
  Characters, Locations, Date, Status, Comments). Click a square to edit that
  cell of the outline table; "Add row" appends an empty row to fill in (a row with no Chapter or Scene yet
  is shown in the matrix and ignored by the other views). Only the edited
  cell changes, and an edit is refused if the table changed under it. Rows are grouped
  under a heading for their Act and, for a scene, its Chapter (from the outline's
  cells or, without an outline file, from the note's folders as named, in any
  language), with one row per chapter or scene. Without an Outline file the
  matrix is read-only and built from your notes. Each column has a
  one-line hint under its title; **Status** is a picker (No Status, TO DO, In
  Progress, First Draft, Revised Draft, Final Draft, Done), and any other value
  typed into the table is kept and flagged with a ⚠.
  The Plot matrix has the same **Create N planned notes** toolbar button as the
  StoryLines view, and a **Create note** link in the first square of a row with
  no note yet.
- **Chronological view** for the StoryLines tab: a read-only view with a single
  line holding every chapter/scene ordered by its in-story date, from the notes'
  `scribe-note-date` property or the Story Outline's `Date` column (the outline
  wins; a ⚠ flags a disagreement). Accepted dates are ISO (`2026`, `2026-11`,
  `2026-11-03`) and full English or Spanish month names (`November 2026`,
  `November 3, 2026`, `3 de noviembre de 2026`); a month followed by one number
  is a year, so stories without a real calendar can use small years
  (`November 1`). Cards show a readable date whatever form was typed. Notes
  with no date, or one that isn't recognized (⚠), sit in a "No date" strip. A
  toolbar button switches between oldest first and newest first, remembered
  per tab. Equal dates keep chapter/scene order. Nothing is written.
- New Story Outline files are created at the full width of the pane (a
  `cssclasses: [scribe-outline-wide]` line in their properties) so the table
  shows more columns. An outline you already have gets the line added the next
  time the plugin reads it, keeping any `cssclasses` it already had.
- **Cards show characters, locations and date from the Story Outline first,
  then from the note.** The outline row wins; when the row doesn't have the
  field, the note's own properties (`scribe-note-characters`, `-locations`,
  `-date`) fills in; when neither has it, nothing is shown. Planned
  cards show their row's values. The Characters view no longer repeats the
  characters on its cards, nor the Locations view the locations. Characters
  and locations each get their own line, and every date, characters and
  locations line has a small icon.
- **`Comments` column in the Story Outline**, and a complete column set: a new
  outline is created with every column, and whenever the plugin reads an
  existing outline it adds any column that is missing, in its usual place (`Scene` after
  `Chapter`; nothing else in the file changes). `Comments` stays in the table; it is never copied into a note.  
- **A card with no Synopsis shows the first paragraph of its note**
  (shortened). The Synopsis comes from the Story Outline, so here the outline
  is read first, and there is more space between it and the date, characters
  and locations under it.
- **Time-gap markers** in the Chronological view: a "…" in a narrow slot
  appears between two cards whose dates are more than twice the average gap
  apart (needs at least three dated cards); hover it for the elapsed time
  ("about 10 years later").
- **Readable dates on every card**, in every view (and now on planned cards
  too): `2026-11-03` shows as "November 3, 2026" in the title language. A date
  that isn't recognized is shown as typed.
- The **Note title / folder name language** setting shows an example of the
  words it reads (`Act, Chapter, Scene` or `Acto, Capítulo, Escena`) and
  updates it when you change the language.

### Fixed
- **Generate Story Outline from notes** now fills the whole outline: `Act` (from
  an `Act I` folder), `Chapter`, `Scene`, `Line`, and the note's `scribe-note-*`
  properties (`Characters`, `Locations`, `Date`, `Status`). Before it wrote only
  Chapter, Scene, Line and an empty Synopsis. A note not placed on a line yet is
  given the topmost line, as the board does.

### Changed
- The tab is now titled **(SL) Visualization: <view>** (for example "(SL)
  Visualization: Plot matrix") and the title follows the view you pick. The
  command is now **Open visualizations** and the ribbon tooltip "(SL)
  visualization: Open" (the command's id, and so any hotkey, is unchanged).
- **The Story Outline now takes precedence over a note's properties** for the
  date, characters and locations, everywhere (cards, Characters, Locations and
  Chronological views): outline row first, then the note, then nothing. Before,
  the note won (and the Characters / Locations views showed the union of both).
  Writers without an outline file are unaffected. When both have a value and
  they differ, the outline's is shown and the existing ⚠ explains the
  difference. The same ⚠ appears when the outline row leaves the field empty
  while the note has a value (the note's is shown) in the Characters,
  Locations and Chronological views.
- Moved the confirm modal from `src/views/` to the new `src/utils/` folder,
  since it is general-purpose and can be reused from any view or settings tab.
  The Goals and Stats plugin now shares this exact file in the same location. No change in behavior.
- Unified the README and contributing docs with the other Scribe of Lagash
  plugins: same structure, commands, link style and formatting, plus a note on
  how the plugins relate and corrections to statements that no longer matched
  current behavior.

## [0.12.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.12.1) - 2026-10-03

### Changed
- **US English throughout.** The settings heading "Behaviour" is now
  "Behavior", and the text written into a new Story Outline file now says
  "organized" and "Also recognized". The docs (AGENTS.md and the feature plans)
  were converted too, and AGENTS.md now asks for US English only.

## [0.12.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.12.0) - 2026-10-03

### Added
- **Locations view** for the StoryLines tab: the same read-only view as
  Characters, with one line per location, built from the notes'
  `scribe-note-locations` frontmatter and the Story Outline's `Locations`
  column.

### Changed
- **Places are now locations.** The frontmatter key is `scribe-note-locations`
  and the Story Outline column is `Locations`. The old `scribe-note-places` key
  and `Places` column are still read, but never written — rename them when
  convenient.

## [0.11.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.11.1) - 2026-10-03

### Changed
- Update part of the README documentation to improve clarity and readability on the 
  Obsidian community page.

## [0.11.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.11.0) - 2026-10-02

### Added
- **Characters view mode** for the StoryLines tab: a combo box at the top right
  switches between **StoryLines** (unchanged) and a read-only **Characters**
  view with one line per character, built from the notes'
  `scribe-note-characters` frontmatter and the Story Outline's `Characters`
  column (merged; a ⚠ flags notes and rows that disagree). Nothing is saved in
  this mode, and each tab remembers its mode.

## [0.10.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.10.0) - 2026-10-01

### Added
- The **Story folder** setting now offers type-ahead folder suggestions as you
  type, and only applies the typed path when you click **Set** (or press
  Enter), validating first that the folder actually exists.

### Changed
- The settings tab now groups its rows under **Scope** (Story folder,
  StoryLines file name, Story Outline file name) and **Behavior** (Title /
  Folder language) headings, instead of one flat list.
- **Story folder** is now a single folder (one story per vault) instead of a
  list — the story-switcher dropdown in the StoryLines toolbar is gone.
  Existing configurations are migrated automatically: the first folder you
  had listed becomes the new single Story folder.
- Removed the two `!important` overrides on the StoryLines tab-header icon's
  active-tab colour (added in 0.9.3). The active-tab rule now targets the tab
  header's `svg` directly instead of `.workspace-tab-header-inner-icon` — the
  same element Obsidian's own active-tab rule sets `color` on — so the colour
  is applied directly to the icon rather than inherited from that parent, and
  wins over the inherited value without needing to out-specify Obsidian's rule.

## [0.9.5](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.9.5) - 2026-09-24

### Added
- README **Installation** section: the minimum Obsidian version requirement,
  a link to the community plugins
  page, and a link to the latest release for manually copying `main.js`,
  `manifest.json`, and `styles.css` into the vault's plugins folder.
- README **About the name** section explaining "Scribe of Lagash" — "Scribe"
  for the writer at the center of every plugin in the series, "Lagash" for
  *Nippur de Lagash*, the classic Argentine comic.

### Changed
- README images now reference `raw.githubusercontent.com` absolute URLs
  instead of relative `docs/images/...` paths, so they render correctly
  wherever the README is displayed off of GitHub (e.g. the Obsidian community
  plugins page).

## [0.9.4](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.9.4) - 2026-09-22

### Added
- Screenshots for the StoryLine tab and Story Outline file in the README's "Current features" section.
Changed
- "Scribe of Lagash Plugins" section links in the README with plain markdown links.

### Changed
- `npm run lint` now runs
  [`eslint-plugin-obsidianmd`](https://github.com/obsidianmd/eslint-plugin)'s
  recommended config — the same checks Obsidian's plugin review runs — in
  place of a hand-rolled `@typescript-eslint` setup, and lints the whole repo
  (`eslint .`) instead of just `src`/`tests`. `tsconfig.json` now enables
  `strict` mode (plus `noImplicitReturns`, `noFallthroughCasesInSwitch`,
  `skipLibCheck`, `forceConsistentCasingInFileNames`) instead of the two
  individual flags it had before.
- CI and release workflows use `actions/checkout`/`actions/setup-node` v6
  (was v4) with npm dependency caching.
- Tooling config (devDependencies, `eslint.config.mjs`, build scripts) now
  matches the sibling `scribe-of-lagash-goals-stats` plugin, so the two
  repos stay easy to cross-maintain.
- Added a new `npm run lint:css` check using
  [`stylelint-config-obsidianmd`](https://github.com/obsidianmd/stylelint-config)
  — the same CSS rules Obsidian's plugin review runs (no `!important`, no
  external `url()`s, …) — wired into `npm run validate` and CI. The two
  `!important` uses from 0.9.3 (active-tab icon colour) are still needed —
  confirmed by trying to out-specify Obsidian's own rule instead, which
  didn't win in practice — so they're kept, now with an inline
  `stylelint-disable-next-line` and the reasoning documented in
  `styles.css`.
- stroke-width in the icon now in 11.

### Fixed
- A few Notice/command strings said lowercase "story outline" instead of the
  "Story Outline" feature name used everywhere else in the UI.

## [0.9.3](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.9.3) - 2026-09-14

### Changed
- Narrowed the StoryLines tab icon's `!important` (flagged by Obsidian's
  plugin review) to only the active-tab rule — the unfocused-tab rule doesn't
  need it. A same-specificity `.is-active` selector was tried first but the
  active tab still lost the brand colour, so Obsidian's own rule for that
  state must chain more ancestor classes than can be matched without
  duplicating an internal selector; `!important` on just that one rule is
  the reliable fix.

## [0.9.2](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.9.2) - 2026-09-14

### Changed
- The StoryLines view's tab icon now uses the same brand colour as the ribbon
  icon, in both the unfocused and focused (active) tab states — it previously
  followed the theme's default icon colour instead. The tab title also now
  reads "(SL) StoryLines" instead of "StoryLines".
- "Book" is now "story" throughout the UI and documentation (e.g. **Book
  folder** is now **Story folder**, "Setting up a book" is now "Setting up a
  story", the empty-state prompt, and the Lines/Outline file template text) —
  wording only, the underlying `bookFolders` setting and code are unchanged so
  existing configurations aren't affected.
- Documentation and plugin metadata (README, AGENTS.md, CONTRIBUTING.md, the
  outline-file plan doc, `package.json`, `manifest.json`) now say "writers"
  instead of "novelists" and "story" instead of "novel" or "book" throughout.

## [0.9.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.9.1) - 2026-09-05

### Changed
- **Align cards to Story Outline** now moves a real note onto the line its
  outline row names, the same way it already did for a ghost card — until now
  it only reset the real note's column, leaving it on whatever line a past
  drag had put it on. A real note with no row, or whose row names no line (or
  one that isn't in `Lines.md`), is left on its current line, same as before.

### Fixed
- Moving a card (or renaming a line, or undoing) snapped the board's scroll
  position back to the top-left. `render()` always tears down and rebuilds the
  view's DOM from scratch, including the scrollable board, so the browser
  reset its scroll offset along with it. The old scroll position now carries
  over to the rebuilt view; switching books still starts back at the top-left,
  since that's a genuinely new view.
- A card's ⚠ discrepancy mark could be invisible on a title long enough to
  fill its 2-line clamp (0.9.0's fix for the card-height bug above) — the mark
  was a child of the clamped title, so the clamp truncated it away along with
  the overflowing title text. The mark now sits in its own row next to the
  title instead of inside it, so it's never clipped regardless of title length.

## [0.9.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.9.0) - 2026-09-05

### Added
- The Story Outline table's `Chapter`/`Scene` cells can now carry free text
  after the number, e.g. `1 - The beginning`, the same way a note's own title
  can — the plugin previously required a bare number and silently dropped any
  row that had trailing text. The free text carries through into the planned
  note's filename and the placeholder card's label (`Chapter 1 - The
  beginning.md`), while matching against real notes still goes by number
  alone.

### Fixed
- A placeholder/real card's title could get clipped at the top of the topmost
  line — most noticeable with the free-text titles above, which routinely wrap
  to two lines where a bare number never did, making the card taller than the
  line row it's centred on. Card titles now clamp to two lines and the line
  row is taller, so a card no longer overflows past its row.

## [0.8.2](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.8.2) - 2026-09-05

### Fixed
- `reconcileOutline` could bind a Story Outline row to the wrong note whenever
  two rows planned the same chapter/scene number under different
  chapters/acts (e.g. "Chapter 1/Scene 1" and "Chapter 2/Scene 1") and only
  one of them had a real note yet: the unwritten row's fallback lookup
  matched by type + number alone, with no folder/act context, so it could
  "steal" the other row's already-correctly-matched real note and mark it
  with a bogus "story outline expects it under …" discrepancy. The fallback
  now only binds a note nobody else has already claimed, and only when
  exactly one such candidate remains (or, when several share the number,
  exactly one of them sits in the row's expected folder) — otherwise the row
  is left as a ghost instead of guessing.
- Added a new warning for two or more real notes that genuinely can't be told
  apart — same chapter/scene number *and* the same containing folder (e.g.
  "Chapter 1" and "Ch. 1" both directly under the same act) — since the Story
  Outline has no way to know which one a row refers to. The same number
  repeated under a *different* chapter or act (the normal case) is not
  flagged.

## [0.8.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.8.1) - 2026-09-05

### Added
- The settings tab now also implements Obsidian's declarative settings API
  (`getSettingDefinitions()`, added in Obsidian 1.13.0), so its settings show
  up in Obsidian's global settings search. The existing imperative `display()`
  method is kept as a fallback for Obsidian versions older than 1.13.0 — both
  now share the same row definitions so they can't drift apart.

### Fixed
- `tsconfig.json`'s `lib` list was missing `ES2017`/`ES2018`/`ES2019`, so type
  info for `Object.entries`, `.padEnd`, and `.flatMap` silently came from
  `@types/node`'s ambient globals instead of being genuinely resolved. Obsidian's
  plugin review (which doesn't have that fallback) flagged the calls as
  `@typescript-eslint/no-unsafe-call` ("unsafe call of an error or any typed
  value"); our own `npm run lint` didn't, since it has `@types/node` available.
- Dropped a redundant `as Record<string, unknown>` assertion in
  `parseLineLayout` (`lineLayout.ts`) flagged by the same review pass — the
  `typeof value !== "object"` guard and the existing cast two lines below
  already make the loop body safe without it.

## [0.8.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.8.0) - 2026-09-04

### Changed

- **BREAKING:** the note frontmatter keys are renamed from
  `scribe-visualization-*` to `scribe-note-*`
  (`scribe-note-date`, `-characters`, `-places`, `-status`) — one
  per-note vocabulary shared across the Scribe of Lagash series. The plugin no
  longer reads the old keys; run a vault-wide find-and-replace on existing
  notes.

### Fixed
- The **Story Outline file name** setting no longer creates a file for every
  keystroke while you type the name (typing `Test.md` used to leave behind
  `(SL) T`, `(SL) Te`, … in the vault).

### Changed
- The Story Outline file is now created only when you click the new **Create**
  button next to the setting, not automatically when the name is set.
- The `.md` extension is now optional in both **StoryLines file name** and
  **Story Outline file name** — `StoryLines` and `StoryLines.md` (or `Outline`
  and `Outline.md`) resolve to the same `(SL) …md` file.

## [0.7.3](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.7.3) - 2026-09-04

### Fixed
- The eslint code verification was missing some rules that Obsidian
  notified as issues. We included those rules in our check.
- More fixes from the Obsidian plugin guidelines: dropped the plugin-name
  heading from the settings tab, the "Generate story outline" command now
  edits the file through `Vault.process`, and the StoryLines view cleans up
  a drag left in progress if the view is closed mid-drag.

### Changed
- Build and test on Node 24 (was Node 20): CI/release workflows and
  `@types/node` bumped, and the test script now passes an explicit glob to
  `node --test` since Node 24 no longer scans a directory argument.

## [0.7.2](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.7.2) - 2026-09-03

### Fixed
- The plugin no longer detaches its StoryLines view on unload. Obsidian already
  tears down a plugin's views when it unloads; doing it by hand also threw away
  the leaf's position, so the view jumped back to a new tab instead of
  reopening where you had docked it.
- We fixed several errors found in the automatic code analysis from Obsidian.  

## [0.7.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.7.1) - 2026-09-03

## [0.7.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.7.0) - 2026-09-03

### Added
- Real cards now show their note's word count, bottom-right, excluding
  frontmatter.
- **Free column placement on the StoryLines view.** Columns are now a single
  grid shared by every line: a card's default column is its position in reading
  order, so a chapter on line 2 lines up with where it would sit if the book
  were one line. Drag a card to any column and leave gaps between cards;
  dropping onto a column another card already holds pushes that card (and its
  right-hand neighbours on the line) over. Faint guides mark the column
  boundaries. When a Story Outline is configured, a new **Align to Story Outline
  order** toolbar button snaps the board back to the outline in one undoable
  step — placeholder cards return to the line their row names and every card's
  column resets to reading order (real notes keep their line). Existing
  StoryLines files are otherwise left exactly as they were.

### Fixed
- Manuscript order now compares numbered folders by their number, so a book that
  keeps each chapter's scenes in a `Chapter N` sub-folder no longer sees
  `Chapter 10` sort between `Chapter 1` and `Chapter 2`. Roman-numeral act
  folders (`Act IX` vs `Act X`) sort by value too; non-numbered folders still
  sort as plain text.
- **Generate story outline from notes** no longer emits an empty, unusable row
  for a standalone unit (`Prologue`, `Epilogue`, …) — the Story Outline table
  is keyed by Chapter/Scene number and can't represent those. The command's
  notice now reports how many notes it skipped.

### Changed
- A newly created line — from "Add line", "Create lines", or the story
  outline — now gets a random color from a small curated palette instead of
  always starting out the same theme-accent color.
- Renamed the "Lines" feature to **StoryLines** and the "Outline" feature to
  **Story Outline** throughout the UI and docs (settings, commands, notices,
  the view's tab title), and the outline table's **Summary** column to
  **Synopsis**. The default StoryLines file name is now `StoryLines.md`.
- Create new directory for `tests`.
- Documented the supported book layouts (chapters as files vs. folders of
  scenes, acts, chapterless scenes, deeper nesting) and the rule that a book
  must pick one chapter style — in the README, the plugin settings, and the
  comment written at the top of a new Story Outline file. The Story Outline
  file comment now also spells out which columns to fill for each layout.
- The README now lists every recognised title word per language (English and
  Spanish), as an English-keyed table.

## [0.6.2](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.6.2) - 2026-09-02

### Changed
- Fix process to add release notes from CHANGELOG file.

## [0.6.1](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.6.1) - 2026-09-02

### Changed
- Add release notes from CHANGELOG file.

## [0.6.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.6.0) - 2026-09-02

### Added
- The outline file's `Line` column can now create lines. When a book has no
  Lines file, the "Create lines from outline" prompt builds one line per `Line`
  value and places each existing note on the line its outline row names. When a
  Lines file already exists and the outline names a line it doesn't have, a refresh
  button appears in the toolbar; clicking it adds those lines (theme-accent
  colour) in one undoable step. Lines are only ever added — never renamed,
  recolored, reordered, removed, and no existing card is moved.

### Changed
- The Lines file and Outline file are now created with a `(SL) ` prefix on their
  configured name, so they stand out among the book's notes — e.g. `StoryLines`
  becomes `(SL) StoryLines.md` and the default becomes `(SL) Lines.md`. Set the
  name without the prefix in settings; the plugin adds it.
- The line names will use the same color that the line and we add an icon in the count cards number.

## [0.5.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.5.0) - 2026-09-01

### Added
- **Outline file** — an optional per-book Markdown table for planning chapters
  and scenes before the notes exist (columns Act / Chapter / Scene / Line /
  Summary, plus optional Folder / Date / Characters / Places / Status). Turn it
  on by naming it in the new **Outline file name** setting; a file that doesn't
  exist yet is created with an empty skeleton, and the plugin never rewrites it.
  - Rows with no matching note show as dashed **placeholder cards** on the line
    view, on the line and in the manuscript position the row implies. Drag them
    to reorder or move them between lines just like real cards (a dragged
    placeholder that no longer matches its row's Line gets a ⚠ marker). Click
    one (or the toolbar's **Create N planned notes**) to create the note —
    parent folders, the Summary as the body, and any Date/Characters/… cells as
    frontmatter — and it lands where the placeholder was.
  - A row's **Summary shows on its card** (placeholder or real), and if the row
    disagrees with reality (wrong line, wrong folder, chapter vs. scene) the
    card gets a ⚠ marker — the folder/file structure and `Lines.md` still win,
    nothing is rewritten.
  - Diagnostics list outline rows that name an unknown line and notes that no
    row covers. New command **Generate outline from notes** fills a still-empty
    table from the book's current notes.

### Changed
- The icon description (hover) in the sidebar was updated to "(SL) Visualization: Open lines"
- The icon in the sidebar has now custom colors (depend of light/dark scheme)

### Removed
- The pre-0.4 back-compat shims: a `Timelines.md` is no longer renamed to
  `Lines.md` on open, and the legacy `timelines:` frontmatter key is no longer
  read. The plugin has no released users relying on them.

## [0.4.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.4.0) - 2026-08-31

### Added

- Spanish title parsing: notes named `Capítulo 3`, `Cap. 3`, `Escena II`,
  `Prólogo`, `Epílogo`, … (accents optional) are recognised when "Título
  language" is set to Español in settings. The dropdown now shows language
  names rather than codes.

### Changed

- **"Timeline" is now "line".** The horizontal tracks are *lines*, a book has a
  *line view* (ribbon icon / "Open lines" command), and its layout is stored in
  a **Lines file** (`Lines.md`; an existing `Timelines.md` is renamed on first
  open). Types, settings, and CSS classes renamed to match.
- Line view restyled: each line is a thin coloured rule with the chapter/scene
  cards sitting on top of it, instead of a tinted band. Cards stay opaque on
  hover, have a soft shadow and a coloured left edge, and a dragged card now
  tracks the pointer exactly.
- Line headers: the name shows as plain text and only turns into an input when
  clicked, with the card count `(2)` shown next to it (and hidden while editing).

### Removed

- The "Open simple timeline" list view and the Bases timeline view. The line
  view (and a coming chronological view) replace them.
- The `scribe-visualization-type`, `-order`, and `-timelines` frontmatter keys.
  A note is a chapter/scene by its **title**, its order by **folder structure
  then title number**, and its line membership by the Lines file. `-date`,
  `-characters`, `-places`, and `-status` stay.

## [0.3.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.3.0) - 2026-08-31

### Changed

- **License changed from GPL-3.0-or-later to MIT** to align with the rest of the
  Obsidian plugin ecosystem.

## [0.2.0](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.2.0) - 2026-08-31

### Added

- Timeline canvas editing: drag a card along a lane to reorder it or onto
  another lane to move it; add, rename, recolor, reorder and delete lanes from
  the lane headers and toolbar. New chapters/scenes are auto-placed on the top
  lane. Every change saves to `Timelines.md` (debounced) and `Mod+Z` / the Undo
  button step back through changes.

### Removed

- `scribe-visualization-parent` frontmatter key. The scene → chapter
  relationship is now derived only from folder nesting (a scene note lives in
  its chapter's folder), keeping the schema and settings smaller.

## [0.1.2](https://github.com/aescanes/scribe-of-lagash-visualization/releases/tag/0.1.2) - 2026-08-29

Re-release of 0.1.1 with the packaging fixed (see 0.1.1 below). No functional
change over 0.1.1.

### Fixed

- The version bump no longer skips `version-bump.mjs`, so `manifest.json` and
  `versions.json` now track the released version. A `postversion` hook
  (`version-tag.mjs`) also writes the matching `CHANGELOG.md` section into the
  git tag message.

## [0.1.1] - 2026-08-29

Superseded by 0.1.2 the same day: this release's `manifest.json` was left at
`0.1.0` because the version script did not run. The changes it was meant to
carry:

### Added

- Book-folder scanning: point the plugin at a folder and its notes are
  recognised as chapters or scenes by parsing their title (e.g. "Chapter 1",
  "Scene II", "Prologue"; English patterns, roman numerals decoded). Frontmatter
  `scribe-visualization-type` / `-order` override the parsed title.
- Settings for book folders, companion-file name, and title language.
- Per-book companion file (`Timelines.md`) read/write layer — the only file the
  plugin writes.
- Timeline cards show the note title on the first line and its folder path as a
  muted breadcrumb below it (e.g. title "Scene 1", then "Act I - Chapter I").
  The scanned book folder is omitted; the Bases view (which has no book folder)
  shows the full parent path.
- Timeline canvas view (ribbon icon / "Open timeline canvas" command): read-only
  horizontal timeline lanes for a book, cards laid out by their saved column.
  Multiple book folders get a switcher. A book with no companion file yet shows
  a "Create timeline" button that starts a single lane with every chapter/scene
  on it. Notes in the book that aren't recognised are listed separately.
- The original list view stays available as "Open simple timeline".

### Changed

- The Bases view is now named "Scribe timeline" (was "Chapter timeline").
- ESLint config migrated to the flat `eslint.config.mjs` format (ESLint 9).
- Added `npm test` (Node's built-in test runner via esbuild; no new dependency).

### Fixed

- The index could stay empty after a cold Obsidian start, and title-only notes
  (no frontmatter) that were newly created did not appear. The first scan now
  waits for `onLayoutReady` / `metadataCache` "resolved", and the index also
  watches `vault` create/delete events (debounced).

## [0.1.0] - 2026-08-28

### Added

- Timeline view: a standalone view listing chapters/scenes chronologically,
  with optional filtering by named timeline.
- Chapter timeline Bases view: the same rendering registered as a view type
  inside Obsidian's core Bases plugin, driven by Bases' own filter/sort/
  group-by-property UI.
- `scribe-visualization-*` frontmatter schema for tagging notes as chapters
  or scenes.
