# Changelog

All notable changes to tvision-rs will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
except that the first subsection is called `New` rather than `Added`. The release
workflow matches on `### New`; renaming it silently drops the section from the
release notes.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `[Unreleased]` section accumulates changes on `main`; the release moves it
into a dated, versioned section.

## [Unreleased]

### New

### Changed

### Fixed

## 0.19.1 - 2026-12-15

### New

- **A `ParamText` can be changed after it is inserted into a dialog.** It now answers `as_any_mut`, so the owner can reach it with `child_mut(id)` and a downcast and call `set_text`; before, the downcast returned nothing and the new text never showed. `ParamText::text` returns the current text.

### Fixed

- **The shell's cursor is visible again after a program quits.** Leaving the program (normally, on a panic, on a signal, or on suspend) left the terminal cursor hidden, so the shell prompt seemed to have no cursor until `tput cnorm` or `reset`. The terminal restore now shows the cursor before it hands the screen back.

## 0.19.0 - 2026-12-14

### New

- **`Command::LIST_ITEM_FOCUSED`: lists now report when the user moves the focused item.** `ListBox`, `SortedListBox`, the history and file lists and `Table` broadcast it, with the list's (or table's) id as `source`, after a key, a mouse click or drag, type-to-search or the scroll bar moves the focus. Focus changes made by the program (`new_list`, `set_value_ctx`) stay silent, so a dialog can copy the focused row into another field without its own updates echoing back; before, a mouse drag reached the list without the dialog seeing it at all. Custom list widgets can re-route it through the new `ListViewer::on_user_focus_moved` hook.

### Fixed

- **Developer guide corrections.** The installation page's example for turning off `os-clipboard` now uses the released crate instead of the git `main` branch, and its build output no longer shows `Compiling tvision-rs v0.1.0`. The view-tree chapter no longer lists `handle_event`, `set_state`, `valid`, `value` and `set_value` as required `View` methods, and the deviations page gains the missing D16 entry (settable window minimum size).

## 0.18.0 - 2026-10-19
### New
- **`Table` column separators can be made visible.** `Table::with_separators`
  chooses whether the one-cell gap after each column holds a `│` rule:
  `Separators::Off` (the default) keeps the blank gap, `Separators::Header`
  rules the label row only so the header's resize handle has a visible target,
  and `Separators::All` rules the header and between every row's cells.

### Changed
- The guide has a new page, "Extensions beyond Turbo Vision", that lists the
  widgets, options and subsystems tvision-rs adds to Turbo Vision, such as
  `Table`, `Splitter`, the color picker and the keymap. Where the guide and the
  API reference describe one of them, a "tvision-rs extension" note now says so
  and links to that page. The API reference also shows the full documentation of
  types such as `Button`, `InputLine`, `Editor` and `Program`, which was
  written but never appeared on their pages.
- Releases now go through a release pull request. Once it is merged, the
  version tag, the crates.io upload of `tvision-rs-macros` and `tvision-rs`,
  the GitHub release and the versioned documentation follow automatically.
- `tvision-rs-macros` now builds with `syn` 3. A project whose other
  dependencies already use `syn` 3 no longer compiles a second copy of `syn` 2
  for it.

### Fixed
- A `Table` narrower than its columns showed nothing, not even the `[ ]`
  check boxes of a multi-select table, and its horizontal scroll bar could
  not bring the columns back. It now keeps each column at its minimum width,
  clips the cells to the view and scrolls sideways. When the check boxes
  alone fill a multi-select table, the scroll bar has no range, and neither
  the arrow keys nor moving the cell cursor scroll columns that cannot come
  into view.
- In the guide, the links to `draw`, `state` and `state_mut` on "The view
  tree" and to `write_bytes` on "Text editing" opened the top of the API page
  instead of the method's entry. They now go to the method.

## 0.17.0 - 2026-10-16

### New

- **`Table` widget.** A sortable multi-column list with a click-to-sort header,
  single or multi selection (a `[ ]` check column), hidden columns, per-row
  text colours, stretching (flex) columns and horizontal scrolling; the
  focused row and the marked rows stay on the same record when rows are
  reloaded or re-sorted. Adapted from tvdocker (MIT, by supertorpe).
- **`Table` columns can be arranged with the mouse.** Dragging the separator
  right of a column label resizes the column, dragging a label moves the
  column, and a right-click on the header opens a menu that shows or hides
  columns (also reachable as `Command::TABLE_COLUMNS`). `Table::column_layout`
  and `set_column_layout` save and restore the arrangement, and every change
  by the user broadcasts `Command::TABLE_COLUMNS_CHANGED`.
- **`Table` cells can be edited in place.** Columns marked `editable` get a
  black-on-gray cell cursor (Left/Right); Enter, F2 or a double-click opens an
  input line over the cell, Enter or Tab stores the text through
  `TableModel::set_cell`, Esc cancels, and a rejected value shows a message box
  and keeps the editor open. In a dialog whose table has an editable column,
  Enter therefore edits the cell instead of pressing the default button.
- An open `Table` cell edit is stored when its dialog or window closes with any
  command but Cancel (a rejected value stops the close); a click elsewhere, or
  a reload that removes the row, discards it. Each stored edit broadcasts
  `Command::TABLE_CELL_EDITED`.
- **Background work can post events.** `Program::put_event` and
  `Program::broadcast` queue an event or a broadcast from the idle hook (or any
  code holding the `Program`); it is delivered on the next pass of the loop.
- **Overwrite mode shows a block caret.** Input lines and the editor now show a
  blinking block caret in overwrite mode (Ins); in insert mode the terminal
  keeps its own caret shape, which is restored on exit and suspend.
- **Common app patterns** page in the guide: focus, resize, cursor, help
  context and key routing, modal results, background work, double-click.
- **Dialogs opened from a view return their field values.** A view that opens a
  dialog with `Context::request_exec_view` now receives the dialog's field values
  in `set_modal_data` (an ordered `FieldValue::List`), unless the dialog was
  cancelled; the close command still follows in `set_modal_answer`. A form or a
  picker no longer needs an `Rc<RefCell<…>>` shared with its caller.
- **Adjustable double-click interval.** `Program::set_double_delay_ms` changes how
  fast two clicks must follow each other to count as a double-click (default
  440 ms).
### Changed

- **A modal dialog alone receives keys and commands.** While a dialog runs,
  menu-bar shortcuts (Alt+F, F3), Alt+1..9 window selection, Alt+X, Tile and
  Cascade no longer act behind it, and a command the dialog does not handle is
  dropped instead of running after the dialog closes. Status-line keys still
  work, as in Turbo Vision.
- **`#[delegate]` refuses a second `ViewState`.** A `#[delegate(to = field)]`
  impl whose `state`/`state_mut` returns anything but `self.field.state()` /
  `self.field.state_mut()` no longer compiles. Such a view looked unfocused
  while it received keys, and resizing used the wrong size; keep the state in
  the delegate field or implement `View` by hand.
- `Command::SCREEN_CHANGED` is removed: nothing ever sent it. To react to a
  terminal resize, override `View::change_bounds` (see the new "Common app
  patterns" page in the guide).
- `Dialog::value()` now returns the dialog's whole record (all its data fields as
  an ordered `FieldValue::List`) instead of nothing.

### Fixed

- The book build (`cargo xtask docs`) uses ammonia 4.1.4; 4.1.2 let an SVG
  `<set>` or `<animate>` tag inject a `javascript:` link (GHSA-m6mh-2hw2-555x).
  The `tvision-rs` crate itself never depended on ammonia.
- **Timers fire while a window or column is dragged or a menu is open.**
  Before, a timer that expired during the drag or while the menu was open was
  lost, so a one-shot timer never fired at all.
- **The mouse wheel stays inside a modal dialog.** A wheel turn over the
  dialog no longer scrolls a list, table or editor behind it.
- The editor's right-click menu inside a window now opens at the pointer;
  before, it could jump to the top-left corner of the screen.
- **Scroll bars follow window resizes.** Lists and scrollable views inside a
  window now update their scroll bars when the window is resized, zoomed,
  tiled or cascaded, when a splitter divider moves, or when the terminal size
  changes; before, Page Up/Down and the scroll bar used the old size.
- **The text cursor is hidden where it cannot be seen**: outside its field,
  outside the window that holds it, past the screen edge, or under another
  window.
- **Double- and triple-clicks now work in real terminals.** Before, they only
  worked in tests: a double-click on a window title now zooms the window, and a
  double-click picks an entry in a list, history or file dialog. In the editor a
  double-click selects a word and a triple-click a line; in an input line a
  double-click selects all text.
- The API reference had 122 broken or misdirected links (for example to
  `View::handle`, which no longer exists); `cargo doc` now builds without
  warnings.

## 0.16.0 - 2026-09-03

### New

- **X11 middle-click paste (PRIMARY selection).** Middle-clicking an `InputLine`
  now pastes the X11/Wayland PRIMARY selection at the click point, and finishing
  a *mouse* selection publishes it, so select-here/middle-click-there works both
  ways with other applications. `Editor` gets the same paste. New
  `Backend::get_primary` / `Backend::set_primary` (both **defaulted**, so an
  existing `Backend` implementor keeps compiling and simply gets the inert
  behaviour), backed by `arboard`'s `LinuxClipboardKind::Primary`.

  PRIMARY has **one** rung — the native clipboard. There is no internal-buffer
  fallback and no OSC 52: with no display (the SSH shape) `get_primary` returns
  `None` and a middle click is inert, because pasting stale in-app text the user
  never selected is worse than doing nothing. Over SSH, shift+middle-click still
  works — the terminal does its own paste and it arrives as `Event::Paste`.

  A **masked** `InputLine` never publishes cleartext to PRIMARY, revealed or not
  — the same rule `do_copy`/`do_cut` already apply to the clipboard. Keyboard
  selection deliberately does not publish; shift+arrow would re-take X selection
  ownership on every keystroke.
### Changed

- **`Editor`: the middle button now carries two gestures, told apart by
  movement.** A middle press released where it started pastes the PRIMARY
  selection; a middle press that moves pans, exactly as before. The pan
  therefore begins one event later, which is imperceptible — and matches the C++
  `while (mouseEvent(...))` loop, whose press already ran no body
  (`teditor1.cpp:540-551`). `EditorTrack::Pan` gained a `moved` flag.

### Fixed

## 0.15.0 - 2026-07-28

### New

- `InputLine::set_value_position(ValuePosition)` chooses which end of a too-wide
  value `set_value` leaves on screen. The default (`End`) is Turbo Vision's
  behaviour — select-all, caret and view at the tail, ready to be replaced by the
  first keystroke — which strands the operator at `…,dc=example,dc=org` for data
  whose *front* identifies it. `Start` homes the caret and the view instead, with
  nothing selected. Governs `set_value` only (both the plain and the
  validator-transfer path); focus behaviour stays with `set_select_all_on_focus`.

- `InputLine` gains a read-only mode: `set_read_only(true)` refuses every change
  to the text while the field stays fully navigable — it takes focus, moves its
  caret, scrolls horizontally, select-alls and copies, unlike a `disabled` field
  which focus skips entirely (so a value wider than its cell can never be read
  to its end). Typing, deleting, cutting and both paste routes are refused; each
  refusal consumes the event and broadcasts `InputLine::READ_ONLY_REJECTED` with
  the field's `ViewId` as the source, so the owner can say which field refused
  and why. Cut and paste are grayed in the command set, closing the menu route.
### Changed

### Fixed

## 0.14.0 - 2026-07-24

### New

- `InputLine` gains password masking: `set_mask(Some(ch))` paints an echo
  character while `value()` keeps the real text and `set_reveal(bool)`
  momentarily shows it; Cut/Copy never place cleartext on the clipboard while a
  mask is set (revealed or not).
- New `RevealEye` toggle and `MaskedInput` composite: a masked field with a
  reveal eye in its last column (mouse press-and-hold to peek; Space for a timed
  or, when `sticky`, latched reveal). The eye glyphs are theme-controlled
  (`Glyphs::reveal_eye_hidden` / `reveal_eye_revealed`); peek duration and
  sticky mode are set via `RevealEyeConfig`.
### Changed

### Fixed

## 0.13.1 - 2026-07-23

### Fixed

- `InputLine` now handles `Event::Paste`, so a terminal bracketed paste
  (middle-click, Shift-Ctrl-V, an X primary-selection paste) inserts at the
  cursor — replacing any selection and clamping to `max_len` — instead of being
  silently dropped. `Editor` already handled bracketed paste; single-line fields
  did not, so terminal pastes into them did nothing. The `Command::PASTE`
  (OS-clipboard / internal-buffer) path is unchanged.
## 0.13.0 - 2026-07-23

### New

- `text::cstrlen` — display width of a `~`-marked control string, ignoring the
  hotkey markers (the companion to `text::width`). Promoted from the byte-identical
  private copies in `Button` and `StatusLine`; useful to anyone laying out around
  a control-string label.
- `dialog::ButtonLayout` (`Classic` / `Uniform` / `Ragged`) and
  `Dialog::set_button_layout` — choose how `button_row` sizes its faces. `Classic`
  (the default) keeps the fixed classic width; `Uniform` grows every face to the
  widest label; `Ragged` sizes each face to its own label. The enum is
  `#[non_exhaustive]`.
- `Dialog::set_button_min_width` — the minimum button face width: a floor in the
  `Uniform`/`Ragged` layouts, and the *exact* width in `Classic` (where the
  minimum is also the maximum). Defaults to `STD_BUTTON`, so nothing changes
  unless set.
### Changed

- `Dialog::button_row` respects the new `ButtonLayout` and minimum. The default is
  `Classic` at `STD_BUTTON`, so **existing dialogs render byte-for-byte
  identically** — the feature is purely opt-in.

### Fixed

- A button label longer than six columns can now render correctly instead of hard
  against its drop shadow: opt a dialog into `ButtonLayout::Uniform` (or `Ragged`)
  before calling `button_row`. Labels such as "Discard" or "Keep editing"
  previously had to be laid out by hand.

## 0.12.1 - 2026-07-17

### New

- `InputLine::select_all_on_focus` (default `true`) with a
  `set_select_all_on_focus()` setter. When set to `false`, the field no longer
  selects its whole content on focus **gain** (the Turbo Vision default) — the
  caret and any existing selection are left as-is and typing inserts rather than
  replacing. Focus **loss** still clears the selection. Lets hosts opt out of the
  select-all-then-replace behaviour for pre-filled or derived fields without
  per-site caret workarounds.
### Changed

### Fixed

## 0.12.0 - 2026-07-06

### New

- `ListViewer::set_find_query` — host-callable find-query setter so an external
  text source (e.g. an `InputLine` above the list) can drive the list's
  incremental find without the list being focused. `clear_find` is now
  `set_find_query("")`.
### Changed

### Fixed

## 0.11.0 - 2026-07-04

### New

- `InputLine::set_cursor_pos`/`home`/`end` for arbitrary caret positioning with
  scroll-into-view.
- `Editor::set_select`/`set_cur_ptr`/`scroll_to`/`track_cursor` — the C++-public
  caret/selection/scroll API is now public (`ctx`-taking, flushing), plus the
  `SM_EXTEND`/`SM_DOUBLE`/`SM_TRIPLE` select-mode constants.
### Changed

- **Breaking:** `InputLine::anchor` is now private (matches C++; use `set_cursor_pos`).

### Fixed

- The screen cursor no longer desyncs when `InputLine` caret fields
  (`cur_pos`, `first_pos`, `sel_start`, `sel_end`) are written directly — the
  cursor is now derived fresh via `cursor_request` on every pump, matching
  C++ `TInputLine::draw` behavior.

## 0.10.0 - 2026-07-03

### New

- `Window::set_min_size`/`with_min_size` (also on `Dialog`) — a raisable
  interactive-resize floor (default `Window::MIN_WIN_SIZE`, 16×6). Every clamp
  path (mouse corner drag, keyboard resize, zoom/restore, owner-driven resize)
  reads it through `size_limits` (D16).
### Changed

### Fixed

- `FileDialog` (49×19), `ChDirDialog` (48×18) and `EditWindow` (24×6) minimum
  sizes are now enforced during interactive drag-resize; previously the drag
  read the plain-window 16×6 floor and ignored their `size_limits` overrides.

## 0.9.0 - 2026-07-03

### New

- `SurfaceRoles` + `DrawCtx::content_surface` — the shared three-surface
  selection rule (`owner_active` recede x self-focus well-vs-surface x
  selectability) every focusable content widget now uses, plus the two new
  role triples it introduces: `Role::ListSurface` (`ListViewer` family) and
  `Role::OutlineSurface` (`Outline`). Themes can now distinguish the focused
  widget among focusable siblings (e.g. dim the unfocused list in a two-list
  shuttle, or the field when a dialog button takes focus).
### Changed

- **Breaking:** `InputLine::set_self_focus_surface` / `with_self_focus_surface`
  removed. The three-surface selection (`Normal`/`Surface`/`Inactive`) they
  opted `InputLine` into is now the **default** for every focusable content
  widget (`InputLine`, the `ListViewer` family, `Outline`) — there is no flag
  to opt into it because it is unconditional. Migration: delete the call — the
  behavior is now the default. Zero visual change under `classic_blue` (every
  role triple collapses to one colour there); themes that give `*Surface` a
  distinct colour will see wider sibling-dimming than before.
- **Breaking:** `ListRoles` gained a `surface` field (the middle role of the
  new triple) — breaking for any literal `ListRoles { .. }` construction.

### Fixed

- `docs.yml` no longer runs on the release workflow's version-bump commit
  (`Release vX.Y.Z`) — that push already gets its docs built and deployed by
  `release.yml`, and the duplicate run raced it for the shared GitHub Pages
  `pages` environment, intermittently failing with "Deployment failed, try
  again later" (seen on the v0.8.0 release).

## 0.8.0 - 2026-07-03

### New

- `redeploy-docs.yml` workflow (workflow_dispatch, `tag` input): rebuilds and
  re-deploys an existing tag's versioned docs — the docs counterpart to
  `republish.yml` for recovering a release whose Pages deploy failed.
- `InputLine::set_self_focus_surface` / `with_self_focus_surface` — opt-in
  three-surface model for single-well forms: only the focused field paints the
  `Role::InputNormal` well, a non-focused field in an active pane uses the new
  `Role::InputSurface`, and an inactive pane still recedes to
  `Role::InputInactive`. Default off = previous behavior; `classic_blue` wires
  all three roles identically, so nothing changes unthemed.
### Changed

### Fixed

- GitHub Pages deploys failed with `deployment_failed`: the wget site mirror in
  `docs.yml`/`release.yml` saved query-string URLs (mdBook's FontAwesome
  `font.woff2?v=4.7.0` refs) as literal `?`-named files, which GitHub Pages now
  rejects (and previously dropped silently, stripping mirrored versions of
  their fonts). The mirror step now renames such files to their query-stripped
  names.
- The Pages site mirror silently dropped every version tree the root redirect
  didn't point at (the redirect has no crawlable links), eroding the
  multi-version site on each deploy. The mirror now crawls each tree listed in
  `versions.json` (plus `dev/`) explicitly.

## 0.7.0 - 2026-07-03

### New

- `Group::set_surface` / `Group::clear_surface` — opt-in focus-aware background
  surface for composite panes: the group fills its own extent with a
  consumer-supplied role pair (`normal` when the pane is focused, `inactive`
  when not) before children draw, keyed on the same signal fanned to children
  as `owner_active`. Default unchanged (no fill, faithful to `TGroup`); zero
  pixel change under `classic_blue`.
### Changed

### Fixed

## 0.6.0 - 2026-07-02

### New

- `DrawCtx::owner_active()` — a draw-time signal (each `Group` fans its own
  `focused` to its children) telling a content widget whether its owning pane is
  the focused one. Content widgets pick their surface from it, so a pane's
  content recedes as a unit when the pane loses focus — fixing multi-field form
  panes and multi-list widgets (e.g. a two-list shuttle) that previously could
  not dim as a whole. rstv deviation: C++ Turbo Vision focus is per-window, with
  no nested panes.
### Changed

- Renamed surface roles onto the owning-pane axis: `ListNormalActive` →
  `ListNormal`, `ListNormalInactive` → `ListInactive`, `OutlineNormalInactive` →
  `OutlineInactive`, `InputPassive` → `InputInactive`. In `classic_blue` each
  `*Inactive` role resolves identically to its active counterpart, so unthemed
  rendering is pixel-identical; a theme may dim the `*Inactive` roles so an
  inactive pane recedes.
- `ListViewer` (and `ListBox` / `FileList` / `DirListBox` / `HistoryViewer`) now
  keys its current-item highlight on the list's own `state.focused` and its row
  surface on `owner_active`, fixing a list that is current in an unfocused
  splitter/shuttle pane still drawing bright/active.
- `Outline` and `InputLine` now pick their row/background surface from
  `owner_active` (the owning pane's focus) instead of the widget's own
  `state.focused`, so their content recedes with an inactive pane.

All `classic_blue` snapshots are unchanged — every `*Inactive` role resolves to
its active colour.

## 0.5.0 - 2026-07-01

### New

- `Role::OutlineNormalInactive`: a focus-aware surface for an `Outline`'s normal
  rows. A focused outline paints normal rows with `Role::OutlineNormal`, an
  unfocused one recedes to `Role::OutlineNormalInactive`, so splitter-pane
  layouts can dim unfocused trees. This is a documented deviation from C++
  `TOutlineViewer` (which has no active/inactive normal). In `classic_blue` it
  maps identically to `OutlineNormal`, so existing themes and snapshots are
  pixel-identical.
### Changed

### Fixed

- `InputLine` now honours `sfFocused` when choosing its background, restoring
  the C++ `TInputLine::draw` fidelity (`getColor(sfFocused ? 2 : 1)`): a focused
  field uses `Role::InputNormal` (`cpInputLine[2]`), an unfocused one the new
  `Role::InputPassive` (`cpInputLine[1]`). Previously both states used
  `InputNormal`. In `classic_blue` the two roles are identical, so there is no
  visual change; a theme may now dim `InputPassive` to signal focus.

## 0.4.0 - 2026-06-30

### New

- `ListViewer` incremental **find mode** (`FindMode::Off`/`Highlight`/`Filter`,
  opt-in via `ListBox::with_find` / `SortedListBox::with_find`): type while a
  list is focused to accumulate a query that highlights the matched substring in
  every row and, in `Filter` mode, narrows the list to its own source. Exposes
  `ListViewer::find_query` / `clear_find`, broadcasts `Command::LIST_FIND_CHANGED`
  (self as `source`), and shows `No match: <query>` when a query filters the view
  empty. The default `Off` leaves the classic type-to-search lookup unchanged.
- `tvdemo` splitter window's "list pane" is now a live filtering `ListBox`
  (fruit items, `FindMode::Filter`): type to narrow, Backspace to widen, Escape
  to clear. The `cargo xtask demo` tour now includes four filter-demo scenes.
### Changed

### Fixed

## 0.3.0 - 2026-06-26

### New

- The collapsed application menu bar's `[⋮]` kebab is now a themable glyph
  (`Glyphs::menu_kebab`, default `"[⋮]"`) instead of a string literal; the
  collapsed bar's width is derived from the glyph's display width, so a theme may
  use a different-width kebab.
- `Deferred::SetFullscreen { window, mode }` variant + `Context::set_fullscreen`
  helper: a window requests fullscreen-mode changes via the deferred queue; the
  pump applies the cross-tree layout (menu bar collapse/restore + bounds, desktop
  re-bound, window re-fit) through the `View` trait with no downcast. The loop
  also re-fits on resize and auto-restores chrome if the fullscreen window is
  removed. Backed by the loop-owned `FullscreenSlot { window, mode }` and the
  `Program.fullscreen` field.
- Frameless fullscreen windows: `Window::set_fullscreen(Fullscreen::{Off,Desktop,Screen})` and a cycling `Command::FULLSCREEN`. `Desktop` hides the frame and fills the desktop; `Screen` also covers the menu row, collapsing the menu bar to a `[⋮]` kebab that opens a corner popup. `Window::client_rect()` exposes the frameless content area.
- Fullscreen decomposed into independent primitives (`set_fullscreen` now
  composes them): `Window::set_bordered(bool, ctx)` toggles the frame border
  independently of fullscreen/zoom and reflows content to the new client area (a
  grow-mode resize + a `(∓1,∓1)` origin shift; owned scroll bars re-derived from
  the `client_rect` formula); `Window::maximize`/`restore`/`is_maximized` are one
  unified maximize through a single `restore_rect` slot shared by the `ZOOM`
  command and fullscreen-Desktop (so they cannot desync). `Window::bordered()`
  reads the border state.
### Changed

- `Window`'s `client_rect()` and title-drag guard now key off the independent
  `bordered` primitive (not the fullscreen mode); the `ZOOM` command routes
  through `maximize`/`restore`. The pre-release `Window::zoom_rect()` accessor is
  replaced by `restore_rect()`/`is_maximized()`.

### Fixed

- Zooming a frameless fullscreen window no longer leaves it small-but-frameless
  with a stale restore slot, and frameless window content now reflows to fill the
  enlarged client area instead of keeping a 1-cell margin (the two coupling bugs
  removed by the orthogonal-primitive rework).
- Frameless windows now keep their scroll bars at the window edges: the vertical
  bar spans from the top screen edge to the bottom (stopping above the horizontal
  bar's row when both are present), and the horizontal bar starts at the left
  screen edge (no left inset). `Window::client_rect()` excludes the scroll-bar
  lanes so content fills up to the bars without overlapping them. The tvdemo
  example (F4 cycles the active window through Off/Desktop/Screen) demonstrates
  the reflow.
- A `Screen`-fullscreen window's right-edge vertical scroll bar no longer collides
  with the collapsed menu bar's `[⋮]` kebab: its top is inset one row so the
  up-arrow clears the kebab (which previously occluded it and stole its click).
  The pump pushes the one-row reservation when a kebab sits above the window.

## 0.2.0 - 2026-06-25

### New

- Hierarchical Tab focus traversal. Tab / Shift-Tab now walk the focusable-leaf
  tree across nested groups — descending into sub-groups (and splitter panes) at
  their first/last leaf and ascending when a sub-tree is exhausted — instead of
  only cycling a window's direct children. `Group::handle_event` advances focus
  one level after the focused child has had the key (so a leaf at its sub-tree's
  edge lets Tab bubble to the parent), and the window wraps at the top. Two new
  `View` hooks support it (forwarded by `#[delegate]`): `focus_to_edge` (enter a
  sub-tree at its first/last leaf) and `has_focusable_leaf` (skip empty
  sub-trees). Composes through arbitrarily nested groups/splitters, and lets a
  multi-widget pane (e.g. a form) be Tab-navigated. Widgets that own Tab (a
  multi-line editor) still consume it; divider resize is unaffected
  (`Command::RESIZE`).
### Changed

- `tvision-rs-macros` now ships a `README.md` (and a `readme` manifest field), so
  its crates.io page renders documentation instead of a blank body. Takes effect
  on the next version publish — crates.io captures the README at publish time and
  cannot backfill it onto the already-published 0.1.2.

### Fixed

## 0.1.2 - 2026-06-23

### Changed

- Release: publish to crates.io via **Trusted Publishing** (OIDC,
  `rust-lang/crates-io-auth-action`) instead of a long-lived `CRATES_IO_TOKEN`
  secret. The `publish` job now requests `id-token: write` and no token secret
  is required. Both crates must have a Trusted Publisher configured on crates.io
  (repo `oetiker/tvision-rs`, workflow `release.yml`).
### Fixed

- Release: the `tvision-rs` crate now requires Trusted Publishing on crates.io,
  which 403'd the token-based publish (run 28026618214) after `tvision-rs-macros`
  0.1.1 had already gone out — leaving a half-published v0.1.1. Added a
  `republish` workflow that finishes a half-published tag idempotently (skips
  crate versions already indexed) via Trusted Publishing.

## 0.1.1 - 2026-06-23

### New

- `examples/external_state.rs` — demonstrates the canonical pattern for feeding
  data from a background thread (or any external source) into the TUI: a zero-
  area `PumpView` drains an `mpsc::Receiver` on each `Event::Timer` tick,
  updates shared `Rc<RefCell<AppState>>`, and broadcasts `REFRESH` so a
  `ListBox`-backed `ListPane` repopulates without holding a `RefCell` borrow
  across the `new_list` / `broadcast` calls.
- `tvision_rs::Deferred` is now re-exported at the crate root (alongside
  `Context`, `DrawCtx`, etc.), so consumers writing headless tests no longer
  need the two-segment path `tvision_rs::view::Deferred`.
- `Outline` now implements `View::value()`, returning
  `Some(FieldValue::Int(foc))` — the focused node's DFS index — consistent
  with `ListBox`. Previously it inherited the default `None`.
### Changed

- `Outline` now auto-seeds its scrollbar limits and focus on first
  display/interaction (the first context-bearing lifecycle call —
  `handle_event`, `set_state`, or `on_bounds_changed`), so `ov_update` no
  longer needs to be called manually just to populate it after construction.
  An explicit `ov_update` is still required after mutating the tree (swapping
  `root`, or expanding/collapsing nodes programmatically).
- CI: bump `actions/checkout` to v5 and pass the crates.io token via the
  `CARGO_REGISTRY_TOKEN` env var instead of the deprecated `cargo publish
  --token` flag, clearing the Node-20 and cargo deprecation warnings in the
  release workflow.

### Docs

- `Outline::new` / `OutlineViewerState::new`: documented that `ov_update` only
  needs to be called after **mutating** the tree (swapping `root`, or
  expanding/collapsing nodes programmatically); the initial population is
  auto-seeded on first display (see _Changed_), so no manual call is required
  after construction.
- `Program::set_on_idle`: added a **"Driving the UI from external / async data
  sources"** note with a code sketch of the `Rc<RefCell<AppState>>` +
  `broadcast` pattern.
- `Context::set_timer`: added a **note** describing the view-owned periodic-
  drain variant (zero-area pump view + `Event::Timer` + `broadcast`), with
  cross-references to `set_on_idle`.
- `Context::broadcast`: added a brief note cross-referencing the external-state
  pattern documented on `set_on_idle` and `set_timer`.
- `InputLine::new`: added a **headless / unit-test** note: a standalone
  `InputLine` constructed outside a `Program` must have
  `state.state.selected = true` set manually to receive key events — useful for
  consumers writing view-level unit tests with a hand-built `Context`.

### Fixed

## 0.1.0 - 2026-06-22

### New

- Initial public release of `tvision-rs` — an idiomatic Rust port of Turbo Vision
  (magiblot/tvision): the `View` trait + `ViewState` composition, the single
  event loop and deferred-effects channel, the core widget set (windows,
  dialogs, menus, buttons, input lines, list/scroll views, validators, color
  picker, …), the `Theme` palette system, and the `crossterm`-backed terminal
  `Backend` with a `HeadlessBackend` for snapshot testing.
### Changed

### Fixed
