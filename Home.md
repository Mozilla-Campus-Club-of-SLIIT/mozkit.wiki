# Mozkit Wiki

**Mozkit** is a terminal UI (TUI) system-setup kit built by the **[Mozilla Campus Club of SLIIT](sliitmozilla.org)**. It's the kind of tool you'd run on a fresh Linux machine to apply presets, configure tools, and install software packages, navigated entirely with the keyboard inside a styled terminal interface.

It is a single, self-contained Go binary with no external services, databases, or network calls. All menu content and installable "scripts" are defined in TOML files that get embedded into the binary at build time. Also external scripts (written using toml) can be imported and run at run time.

## Pages

- [Tech Stack](Tech-Stack.md) — every library used and what it's responsible for
- [Architecture](Architecture.md) — directory layout, control flow, navigation model
- [Components](Components.md) — walkthrough of each UI component file
- [Engine & Data Model](Engine-And-Data-Model.md) — how TOML is loaded and modeled in Go
- [Script File Format](Script-File-Format.md) — the TOML schema for collections, presets, configs, and packs
- [Getting Started](Getting-Started.md) — build/run instructions and in-app controls
- [Extending Mozkit](Extending-Mozkit.md) — how to add a new preset/config/pack
- [Current Limitations](Current-Limitations.md) — known gaps, including the missing execution engine

## Quick Facts

| blha | blha blha |
|---|---|
| Language | [Go](https://go.dev/) |
| UI framework | [Charm Bubbletea v2](https://github.com/charmbracelet/bubbletea) (Elm-style Model/Update/View) |
| Styling | [Lip Gloss](https://github.com/charmbracelet/lipgloss) |
| License | [Mozilla Public License 2.0](https://github.com/Mozilla-Campus-Club-of-SLIIT/mozkit?tab=MPL-2.0-1-ov-file) |
| Entry point | `cmd/mozkit/main.go` |
| Config format | [TOML](https://toml.io/en), embedded via [`go:embed`](https://pkg.go.dev/embed) |