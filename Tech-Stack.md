# Tech Stack

Mozkit is written entirely in [**Go**](https://go.dev) and depends on the [charm.land](https://charm.land) terminal-UI ecosystem ([Bubbletea](https://github.com/charmbracelet/bubbletea), [Lip Gloss](https://github.com/charmbracelet/lipgloss)) plus one [TOML parser](https://github.com/BurntSushi/toml). There are no runtime services, databases, or network dependencies, it compiles to a single offline binary.

## Direct dependencies

| Module | Package | Role in Mozkit |
|---|---|---|
| `charm.land/bubbletea/v2` | `tea` | The Elm-architecture event loop (Model / Update / View) that drives the whole app. `main.go` builds a `tea.Program` from the root `Model` and calls `.Run()`. |
| `charm.land/bubbles/v2` | `list`, `viewport` | Pre-built widgets: `list.Model` powers every menu screen; `viewport.Model` powers the scrollable script-confirmation screen. |
| `charm.land/lipgloss/v2` | `lipgloss` | Styling and layout — colors, padding, borders, `JoinVertical`/`JoinHorizontal` for composing the header/body/footer. |
| `github.com/BurntSushi/toml` | `toml` | Decodes every `.toml` file (collection, presets, configs, packs, script definitions) into Go structs. |

## Indirect dependencies (pulled in by the above)

These aren't used directly by Mozkit's code but are transitive dependencies of the Charm libraries: `atotto/clipboard`, `charmbracelet/colorprofile`, `charmbracelet/ultraviolet`, `charmbracelet/x/ansi`, `charmbracelet/x/term`, `charmbracelet/x/termios`, `charmbracelet/x/windows`, `clipperhouse/displaywidth`, `clipperhouse/uax29/v2`, `lucasb-eyer/go-colorful`, `mattn/go-runewidth`, `muesli/cancelreader`, `rivo/uniseg`, `sahilm/fuzzy` (powers the `/` fuzzy search in list filtering), `xo/terminfo`, `golang.org/x/sync`, `golang.org/x/sys`.

## Built-in Go standard library usage

- `embed` — `scripts/scripts.go` uses `//go:embed *` to bundle the entire `scripts/` directory (all TOML files) into the compiled binary, so Mozkit ships as a single file with no external data dependencies.
- `os`, `fmt`, `log` — error reporting and process exit codes when TOML files are missing/malformed.

## Why this stack

- **Bubbletea's Model/Update/View pattern** maps cleanly onto a stack-based menu navigator: the root `Model` in `internal/ui.go` just swaps out which `Page` it's currently delegating to.
- **TOML + `embed`** means non-programmers (club members writing install scripts) can contribute new setup scripts as plain data files, without touching Go code, while still shipping as a single portable binary.
