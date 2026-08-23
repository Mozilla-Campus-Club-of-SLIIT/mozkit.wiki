# Architecture

[← Back to Home](Home.md)

## Directory layout

```
cmd/mozkit/main.go        Entry point — builds and runs the Bubbletea program

internal/
  ui.go                    Root Model: navigation stack, Update/View, resize handling
  engine/
    load_scripts.go        Reads embedded TOML → Go structs (Item, Collection, Script)
  components/
    page.go                Page interface implemented by every screen
    list.go                ListPage — the menu screen (wraps bubbles' list.Model)
    script.go               ScriptPage — the script confirmation/detail screen
    header.go               Logo + decorative slashes + breadcrumb bar
    footer.go                Keybinding legend
  assets/
    logo.go                 ASCII-art "MOZKIT" logo rendering
    theme.go                 The 3-color palette (orange / white / gray)

scripts/
  scripts.go                //go:embed * — embeds this entire directory into the binary
  collection.toml            Root menu (3 categories: presets, configs, packs)
  presets/*.toml              One TOML file per installable preset
  configs/*.toml               One TOML file per installable config
  packs/*.toml                  One TOML file per installable package pack
```

## Control flow

```
main.go
  └─ internal.NewModel()
       └─ engine.CollectionList()   // read collection.toml
       └─ components.NewList(...)   // build the root menu

tea.Program.Run()
  └─ Model.Update(msg) on every keypress / resize
       ├─ tea.WindowSizeMsg   → store width/height
       ├─ "enter"             → drill into a category, or open a ScriptPage
       ├─ "esc"                → pop the navigation stack
       └─ ctrl+c                → tea.Quit
  └─ Model.View() on every frame
       └─ renders Header + content.View() + Footer, centered/padded
```

## Navigation model

`internal/ui.go` defines the root `Model`:

```go
type Model struct {
    width   int
    height  int
    content components.Page   // currently displayed screen (ListPage or ScriptPage)
    stack   []engine.Item     // breadcrumb trail of selections made so far
}
```

- **Root screen** — `ListPage` populated by `engine.CollectionList()`, showing the 3 top-level categories from `scripts/collection.toml`.
- **Enter on a category** (stack is empty) — pushes that `Item` onto `stack`, then reloads the list with `engine.ScriptList(item.Target)`, which lists every `.toml` file inside that category's folder (e.g. `scripts/presets/`).
- **Enter on a script** (stack already has 1+ items) — pushes the `Item` onto `stack` again and swaps `content` to a new `components.ScriptPage`, which loads and displays that script's actions via `engine.LoadScript(item.Target)`.
- **Esc** — pops one level off `stack`:
  - From a `ScriptPage`, returns to the category's script list.
  - From a category's script list, returns to the root collection list.
  - At the root, does nothing.
- The header's breadcrumb (`mozkit://presets/...`) is rendered directly from `stack`'s titles, so it always reflects the current depth.

## Polymorphic screens: the `Page` interface

Both `ListPage` and `ScriptPage` implement:

```go
type Page interface {
    Update(msg tea.Msg) (Page, tea.Cmd)
    View() string
    SetSize(width, height int) Page
}
```

This lets `Model` hold a single `content Page` field and treat both screen types uniformly — `ui.go` doesn't need type-specific branches except when it needs to inspect *which* concrete screen is active (e.g. to read the selected list item, it type-asserts `m.content.(components.ListPage)`).

## Rendering pipeline

`Model.View()`:
1. Checks terminal size against a minimum (101×21) via `sizeCheck` — below that, shows a "resize your terminal" message instead of the app.
2. Renders `components.Header(width, breadcrumbs...)` (logo + decorative slashes + breadcrumb bar).
3. Renders `components.Footer()` (keybinding legend).
4. Computes remaining vertical space and calls `m.content.SetSize(...)` so the active screen fills exactly the space between header and footer.
5. Joins header / blank line / content / blank line / footer vertically, then wraps the whole thing in `Padding(1)`.
6. Returns a `tea.View` with `AltScreen = true` (full-screen terminal mode).

See also: [Components](Components.md) for a per-file breakdown, and [Engine & Data Model](Engine-And-Data-Model.md) for how the TOML data becomes these `Item`/`Script` structs.
