# Astral Eclipse

> **Clarity in darkness.**

Astral Eclipse is a cosmic-inspired dark theme for [Notepad++](https://notepad-plus-plus.org/), combining a charcoal canvas with mint accents, lavender keywords, soft rose markup, and warm golden highlights.

Inspired by Andromeda and Dracula Accessible, Astral Eclipse introduces its own refined palette, syntax styling, and editor details to create a cohesive coding experience without overwhelming visual noise.

![Version](https://img.shields.io/badge/version-1.0-00E8C6?style=flat-square)
![Editor](https://img.shields.io/badge/editor-Notepad%2B%2B-D17AF2?style=flat-square)
![Theme](https://img.shields.io/badge/theme-dark-23262E?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-96E072?style=flat-square)

## Features

- **Cosmic color palette** — a balanced combination of cool accents and warm syntax highlights on a charcoal background.
- **Refined syntax highlighting** — clearer separation between keywords, strings, numbers, comments, operators, and markup.
- **Improved editor focus** — mint caret and active-tab accents, subtle current-line highlighting, and muted selection colors.
- **Broad language coverage** — 95 lexer configurations, including search results, inherited from the original theme structure.
- **Consistent editor styling** — coordinated line numbers, folding margins, brace matching, search highlights, and change history indicators.
- **Customizable typography** — configured for JetBrains Mono Nerd Font, with font and size adjustable through Notepad++.

## Installation

1. Download [`Astral-Eclipse.xml`](./Astral-Eclipse.xml) from this repository.
2. Press **Win + R**, enter the following path, and press **Enter**:

   ```text
   %AppData%\Notepad++\themes
   ```

3. Create the `themes` folder if it does not already exist, then copy `Astral-Eclipse.xml` into it.
4. Restart Notepad++.
5. Open **Settings → Style Configurator**.
6. Choose **Astral-Eclipse** from the theme selector, then click **Save & Close**.

For a portable installation, use the `themes` folder in your portable Notepad++ directory instead.

> **Tip:** To complement the editor theme, you can enable Notepad++ dark mode under **Settings → Preferences → Dark Mode**. Editor themes and application dark mode are separate settings.

## Color palette

| Role | Color | Hex |
| :--- | :--- | :--- |
| Background | Charcoal | `#23262E` |
| Foreground | Soft starlight | `#D5CED9` |
| Comments | Lunar gray | `#969BA7` |
| Keywords | Cosmic lavender | `#D17AF2` |
| Strings | Aurora green | `#96E072` |
| Functions / types | Solar yellow | `#FFE66D` |
| Numbers | Amber glow | `#F4B455` |
| Variables / caret | Eclipse mint | `#00E8C6` |
| Operators | Warm coral | `#F1836D` |
| Markup | Nebula rose | `#F47DA9` |
| Errors | Stellar red | `#FF786C` |
| Links / regex | Orbital blue | `#7CB7FF` |
| Current line | Midnight slate | `#2C323D` |
| Selection | Deep orbit | `#384D5D` |
| Editor margins | Shadow charcoal | `#20232B` |

These are the theme's primary color roles; individual lexer definitions may use different assignments.

## Language coverage

Astral Eclipse includes styling for a wide range of Notepad++ languages, including:

| Category | Examples |
| :--- | :--- |
| Web development | HTML, CSS, JavaScript, TypeScript, PHP |
| General programming | Python, C, C++, C#, Java, Go, Rust, Swift |
| Scripting | PowerShell, Bash, Batch, Lua, Ruby, Perl |
| Data and configuration | JSON, JSON5, XML, YAML, TOML, INI |
| Databases | SQL, Microsoft SQL Server |
| Documentation | Markdown, LaTeX |
| Other | Assembly, R, MATLAB, VHDL, Verilog, and more |

The theme XML contains 95 lexer configurations, 1,831 syntax style entries, and 53 global editor style entries. The XML has been checked for well-formedness, but rendering has not been individually tested across all languages or Notepad++ versions.

## Typography

The theme's global font configuration uses:

- **Font:** `JetBrainsMono NFM`
- **Size:** 14 pt

For the intended appearance, install [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads). The font is optional and is not bundled with the theme. You can select another installed monospace font or adjust its size under **Settings → Style Configurator → Global Styles → Global override**.

## Design philosophy

Astral Eclipse is designed around three principles:

- **Clarity:** distinct syntax colors that make code structure easier to follow.
- **Balance:** vibrant highlights supported by subdued backgrounds and secondary elements.
- **Consistency:** a shared visual identity across syntax highlighting and editor controls.

The goal is a dark theme with character that remains practical for everyday coding.

## Contributing

Suggestions, bug reports, and pull requests are welcome. When reporting a styling issue, please include your Notepad++ version, the affected language, a short code sample, and a screenshot if possible.

Palette changes should preserve the theme's charcoal foundation, mint focus accents, and overall visual balance.

## Credits

Astral Eclipse is a derivative theme built upon the work of the following projects:

- [Andromeda](https://github.com/EliverLara/Andromeda) by **Eliver Lara** — original color palette, adapted through the supplied unofficial Notepad++ port.
- [Dracula](https://draculatheme.com/) by **Dracula Theme** — original theme credits and Dracula Accessible lexer structure inherited through the supplied port.
- [Notepad++](https://notepad-plus-plus.org/) — the editor for which this theme is designed.

Astral Eclipse is an independent project and is not an official release of Andromeda, Dracula, or Notepad++.

## License

MIT. See the original attribution and license information retained in [`Astral-Eclipse.xml`](./Astral-Eclipse.xml). Upstream copyright and permission notices must be preserved in redistributed copies, in accordance with the [MIT License](https://opensource.org/license/mit/).

---

**Astral Eclipse · Version 1.0**  
*Clarity in darkness.*
