# Catppuccin for irssi
Catppuccin themes for the irssi IRC client in all four official flavors:

- Latte
- Frappé
- Macchiato
- Mocha

## Files
Generated theme files live in `themes/`:

- `themes/catppuccin-latte.theme`
- `themes/catppuccin-frappe.theme`
- `themes/catppuccin-macchiato.theme`
- `themes/catppuccin-mocha.theme`

The repository-local source of truth is `generate_themes.py`, which renders every theme from the same semantic mapping.

## Installation
1. Copy your preferred theme file into `~/.irssi/`.
2. In irssi, set the theme name to the filename without the `.theme` suffix.
3. Reload irssi's configuration.

Example for Mocha:

```bash path=null start=null
cp themes/catppuccin-mocha.theme ~/.irssi/
```

Then inside irssi:

```text path=null start=null
/set theme catppuccin-mocha
/reload
```

If you want irssi to remember the theme after restart, run `/save` after selecting it.

## Regenerating
This project does not require external dependencies beyond Python 3.

Generate all theme files:

```bash path=null start=null
python3 generate_themes.py
```

Check that generated files are up to date:

```bash path=null start=null
python3 generate_themes.py --check
```

## Design notes
- The themes use irssi 24-bit color escapes so the official Catppuccin palette is preserved exactly.
- Catppuccin neutrals are used for structure, timestamps, comments, and status surfaces.
- Accent colors are reserved for IRC semantics such as highlights, notices, actions, joins, parts, and errors.
- Statusbars receive Catppuccin background colors, while the main chat background continues to come from your terminal.

## Compatibility
These themes are designed for terminals with truecolor support. If your terminal or multiplexer downgrades 24-bit colors, the palette will be approximated poorly.

## Validation
The generated files are validated statically by `generate_themes.py` for balanced block structure, expected outputs, and unresolved template markers.

Runtime loading in irssi is still recommended as a final manual check, especially for:

- normal channel messages
- mentions and highlights
- joins, parts, and quits
- notices and CTCP messages
- statusbar states
