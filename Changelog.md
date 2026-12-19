# Changelog

All notable changes to **Claude Clay Dark** are documented here.

This format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project uses [Semantic Versioning](https://semver.org/).

## [2.1.0] - 2026-12-19

### Added

- Expanded semantic highlighting for structs, type parameters, decorators, regular expressions, and events. Updated matching symbol icons.

### Changed

- Updated Markdown with leaf-green inline code and ochre list markers. Links retain their sky blue, and fenced code keeps its language’s syntax colors.
- Aligned configuration keys, macros, constants, and boolean literals across more languages, including JSON, YAML, INI, Rust, Java, and C#.

## [2.0.0] - 2026-12-19

Claude Clay Dark has a new palette from the editor to the terminal. The theme name stays the same, so existing users can keep their current selection.

### Changed

- Applied Warm Dusk across the window, with a charcoal editor (`#1B1A17`), darker sidebar and title bar (`#161512`), and soft cream text (`#F0E4D2`).
- Reduced the orange tint on hover in menus and lists (`#3D352C`), Settings rows (`#2D2720`), and tabs, toolbars, and secondary buttons (`#3B352D`). Selected rows and keyboard focus outlines remain distinct.
- Updated the README introduction to describe the quiet morning that inspired the palette.
- Paired clay keywords with sky-blue primitive types, mint classes, honey functions, and leaf-green methods. Numbers are violet, booleans are orchid, and nested brackets cycle through ochre, rose, and iris.
- Updated buttons, links, badges, menus, notifications, and command results. Blue text selection remains in place.
- Carried the palette into Git decorations, diffs, the integrated terminal, debugging, and test results.

### Added

- Dedicated colors for modern activity bar and tab states, notebook cells, and keyboard focus indicators.

### Fixed

- Made hovered menu items easier to see by matching list and menu hover colors and adding a selection outline.

## [1.5.12] - 2026-12-19

### Changed
- **Types & Classes Palette**: Updated `#83A598` to `#7DAEA3` across symbol icons (`symbolIcon.classForeground`, `symbolIcon.enumeratorForeground`, `symbolIcon.interfaceForeground`), semantic tokens (`class`, `interface`, `type`, `enum`), and TextMate scopes (`entity.name.type`, `entity.name.class`, `support.type`, `support.class`).
- **Notification & Button Hover Colors**: Updated hover styling:
  - Updated `button.hoverBackground` and `extensionButton.prominentHoverBackground` from `#B9AB97` to `#928374`.
  - Updated `list.hoverBackground` from `#3F3F3F` to `#2a282799` and added `list.hoverForeground` set to `#ddc7a1`.

## [1.5.1] - 2026-12-12

### Changed
- **Surface Palette Refinements**:
  - **Title Bar, Sidebar & Status Bar**: Darkened subtly from `#1A1915` to `#191815`.
  - **Editor Canvas & Surfaces**: Updated editor background, active tab, activity bar, gutter, sticky scroll, widgets, panel, input, terminal, breadcrumbs, and peek view from `#22211D` to `#21201D`.
  - **Top Tab Bar & Inactive Tabs**: Updated from `#292824` to `#282724`.
- **Primary Text & Foreground**: Warmed primary workbench and syntax text from `#DDCCC0` to `#FCF1E3`.
- **Editor Tabs & Orange Badges**:
  - Updated `tab.activeForeground` to `#D8A657`, `modernEditorTab.activeForeground` / `list.inactiveSelectionForeground` to `#A89984`, and inactive/unfocused tab foregrounds to `#928374`.
  - Set `activityBarBadge.foreground` to `#0F1010` for dark contrast on `#D97757` badges and Walkthrough icons.
- **Buttons**:
  - Primary buttons (`button.background`, `extensionButton.prominentBackground`) updated to `#A89984` with `#202020` text and `#B9AB97` hover.
  - Secondary buttons (`button.secondaryBackground`) inverted to `#202020` dark background with `#A89984` text and `#2E2D2A` hover.
- **Notifications & List Highlights**:
  - Updated `notifications.background` and `notificationCenterHeader.background` to `#32302f`, `notifications.foreground` to `#A7A195`, and header/link text to `#928374`.
  - Replaced blue list selections with warm dark tones (`list.activeSelectionBackground` `#20202099`, `list.focusBackground` `#20202080`, `list.inactiveSelectionBackground` `#2e2c2b80`, `#ddc7a1` text) and `#3F3F3F` menu/list hover (`list.hoverBackground`, `menu.selectionBackground`).
- **Borders, Separators & Guide Lines**:
  - Set outer pane & widget dividing lines (`activityBar.border`, `sideBar.border`, `sideBarSectionHeader.border`, `editorGroup.border`, `editorWidget.border`, `editorSuggestWidget.border`, `editorHoverWidget.border`, `panel.border`, `statusBar.border`) to `#0f1010`.
  - Set tab borders (`tab.border`, `editorGroupHeader.tabsBorder`) to `#2a2827`, active tab/activity indicators (`tab.activeBorderTop`, `activityBar.activeBorder`) and `menu.separatorBackground` to `#d8a657`, and `panelTitle.activeBorder` to `#928374`.
  - Updated `focusBorder`, `input.border`, `dropdown.border`, `notifications.border`, `notificationCenter.border`, `notificationToast.border`, `editor.lineHighlightBorder`, and Settings editor borders to `#32302f`.
  - Updated indent guides (`#32302fFF` / `#514945FF`), tree indent/bracket/peek/inputOption borders (`#7c6f64`), editor rulers (`#ab6c7d`), overview rulers, validation borders, and markdown blockquote/separator lines.

## [1.5.0] - 2026-12-08

### Changed
- **Warm Surface Palette**: Shifted core workbench surfaces to warmer olive-charcoal tones:
  - **Title Bar, Sidebar & Status Bar**: Updated from `#171716` to `#1A1915`.
  - **Editor Canvas & Surfaces**: Updated editor background, active tab, activity bar, gutter, sticky scroll, widgets, panel, input, terminal, breadcrumbs, and peek view from `#1F1F1F` to `#22211D` (with sticky scroll border set to `#32312D`).
  - **Top Tab Bar & Inactive Tabs**: Updated from `#262626` to `#292824`.
  - **Menus & Dropdowns**: Updated menu, submenu, and dropdown backgrounds from `#202021` to `#32312D`.
  - **Notifications**: Updated notification toasts and notification center header background from `#292929` to `#2C2B27`.
- **Primary Text & Foreground**: Updated workbench text, editor foreground, symbol icons, variables, properties, parameters, and namespaces from `#DED8CE` to `#DDCCC0`.
- **Action Buttons**: Updated button backgrounds (`button.background`, `button.secondaryBackground`, `extensionButton.prominentBackground`) from `#292929` to `#373633` with `#4A4944` hover state and `#4D4C47` separator.

## [1.4.1] - 2026-10-01

### Added
- **Expanded Language Token Coverage**:
  - Semantic tokens: `operator`, `newOperator`, `stringLiteral`, `customLiteral`, and `numberLiteral`.
  - C++ Operators & Keywords: Added support for `keyword.operator.new/delete/cast/sizeof/alignof/typeid/noexcept/instanceof/wordlike` and `keyword.other.using`.
  - Language-Specific Types: Added deep coverage for Go (`int`, `float64`, `bool`, `string`, `byte`, `error`, `rune`), Java (`primitive`, `generic`, `array`, `token`), C# (`generic`, `modifier`, `variable`), and Groovy.
  - Regular Expression Scopes: Group punctuation and quantifiers styled in dark gold (`#CA8A04`), character classes (`\d`, `\w`, `\s`) in cyan (`#52B2C9`).
  - Markdown Styling: Support for italic, strikethrough, inline code (`#BAD0EC`), list bullets, and diff markup (`markup.inserted` green, `markup.deleted` red, `markup.changed` blue).
  - Web & Scripting Scopes: CSS/SCSS custom properties (`#52B2C9`), parent selectors `&`, Python dictionary keys (`#6A9BCC`), and Python logical operators.
  - Git Rebase: Interactive rebase commands (`#D97757`) and commit SHA hashes (`#827DBD`).
- **UI Hyperlinks**: Mapped `textLink.foreground` to `#7DAEAE` and `textLink.activeForeground` to `#91C4C4` for clean, cohesive links across the workbench.

### Changed
- **Editor Canvas Background**: Updated editor background, tab active background, gutter, sticky scroll, and widgets to a refined `#1F1F1F`.
- **Top Tab Bar**: Set the tab bar container and inactive tabs background to `#262626` while maintaining seamless integration with active file tabs.
- **Activity Bar (Left Sidebar)**:
  - Background updated to `#1F1F1F`.
  - Active/selected item pill background set to `#35322E`.
  - Active icon color set to `#A0917D`.
  - Inactive/unselected icons muted to `#555351`.
- **Action Buttons**: Styled all UI buttons (e.g., "Open Folder", "Clone Repository") with a sleek `#292929` background, `#F0EFEC` warm light text, `#383838` hover state, and `#3D3D3D` separator.
- **Types & Classes Palette**: Separated types and classes from strings, styling them with a distinctive sage/aqua `#83A598` across semantic tokens, TextMate scopes, and symbol icons.
- **Strings Palette**: Enhanced string literals, quoted strings, and template strings to a warm olive `#9FC067`.
- **Operators**: Styled mathematical and symbolic operators (`+`, `-`, `=`, `>`, `<`, etc.) with magenta/purple `#D3869B` across TextMate rules, semantic tokens, and symbol icons.

## [1.3.2] - 2026-08-15

### Changed
- **Settings & Context Menu Popups**: Updated menu background to `#202021` and item hover/selection highlight to `#151515`.
- **Green Syntax Refinement**: Fine-tuned green color across strings, types, classes, interfaces, enums, and symbol icons to `#64C663`.
- **Bracket Highlight Sequence**: Updated to a 3-color cycle: Gold (`#FAC35F`) $\rightarrow$ Violet (`#C882B4`) $\rightarrow$ Ice Blue (`#82AADC`).
- **Brand Terracotta Accents**: Standardized keywords, badges, and breadcrumb focus accents to `#D97757`.
- **Editor Background**: Retained the deep warm `#1A1A19` canvas across editor, gutter, sticky scroll, and widgets.

## [1.3.1] - 2026-08-11

### Changed
- **Booleans & Escape Characters**: Updated `true`, `false`, `null`, and string escape characters (e.g. `\n`) to a distinct cyan (`#52B2C9`).
- **Decorators & Annotations**: Added dedicated styling for Python decorators, Java annotations, and C#/Rust attributes with terracotta (`#D97757`).
- **Template Literals & Interpolation**: Mapped variables inside template strings (e.g. `${variable}`) to dark gold (`#CA8A04`) for easy distinction.
- **Regular Expressions**: Gave regex strings their own dedicated dark gold highlight (`#CA8A04`) so they don't blend with normal text strings.
- **Enum Members**: Added semantic token rules for enum values (e.g. `Color::RED`) to render in purple (`#827DBD`), matching standard constants.
- **Java Paths**: Updated Java package and import paths to standard text color (`#DED8CE`) to prevent keyword blending.
- **Symbol Icons**: Perfectly aligned tree view/autocomplete symbol icons with the syntax palette (Classes/Interfaces to green, Booleans to cyan, Methods to ice blue).
- **Notifications & UI Hover**: Refined notification backgrounds to `#292929` and list/hover highlights to `#333333` for smoother contrast.

## [1.3.0] - 2026-08-04

### Changed
- **Buttons & Sidebar Action Controls**: Updated sidebar/explorer buttons (e.g. "Open Folder", "Commit") to `#363637` background with `#FCFCFC` text and `#474748` hover state.
- **Editor & Sidebar Backgrounds**: Deepened main editor canvas background to `#1A1A19` and Explorer file tree sidebar to `#171716`.
- **Notifications & Messages**: Refined notification toasts & header backgrounds to `#282726` and list hover highlights to `#33332F`.
- **Method & Function Calls**: Mapped method calls (e.g. `.length()`, `.size()`, `plt.hist()`) to a soft ice blue (`#BAD0EC`).
- **C++ & Object Types**: Set `vector`, `class`, `type`, `interface`, and `enum` tokens to `#4EBA65`.
- **Foreground Text**: Updated primary text across editor and UI from `#DDD9D1` to `#E8E4DC`.
- **Rainbow Brackets**: Fine-tuned 5-color bracket highlight sequence: Yellow (`#FAC35F`) → Violet (`#C882B4`) → Yellow (`#FAC35F`) → Green (`#91C882`) → Blue (`#82AADC`).

## [1.2.0] - 2026-08-03

### Changed
- **Buttons & Sidebar Controls**: Updated sidebar and UI action buttons (e.g., "Open Folder", "Commit") to `#313130` background with crisp `#FAF9F5` foreground text.
- **Search & Quick Input Borders**: Mapped Command Palette (`Ctrl+Shift+P`) and settings search bar focus borders to `#2A78D6`.
- **Git Status Colors**: Refined Git added (`#38A660`) and modified (`#E0AD72`) colors for enhanced gutter and sidebar visibility.
- **Bracket Highlights**: Updated rainbow bracket palette sequence to Yellow (`#FAC35F`) → Violet (`#C882B4`) → Blue (`#82AADC`) → Green (`#91C882`).
- **Function Calls vs Definitions**: Adjusted Python/Jupyter `.ipynb` function and method call highlights to blend with `#DDD9D1` while retaining gold (`#FAC35F`) for function definitions.
- **Macros**: Added dedicated C/C++ macro token coloring (`#FAC35F`).

## [1.1.1] - 2026-07-19

### Fixed
- Bracket Highlights: Removed duplicate yellow (`#FBBC04`) on levels 1 and 2. Shifted all bracket colors forward and added Claude Orange (`#D77757`) as the new 6th level for a complete, distinct color cycle: Yellow → Blue → Green → Purple → Red → Orange.

## [1.1.0] - 2026-07-19

### Changed
- **Editorial Minimalism**: Enforced 'Invisible Chrome' by making all structural UI panel borders and notification borders completely transparent (`#00000000`).
- **Strategic Spotlight**: Replaced 'Tech Blue' (`#6A9BCC`) borders with a 'Warm Silver' (`#C3C2B7`) spotlight on strictly active elements (tabs, panels, etc.).
- **Typography & Warmth**: Changed primary foreground text across the editor from clinical white (`#EAECF0`) to a warm parchment white (`#E7E6E1`) for a printed paper aesthetic.
- **Brand Accents**: Updated activity bar notification badge to True Claude Orange (`#D77757`) to act as a focused focal point.
- **Terminal & Notifications**: Aligned terminal cursor color to 2026 dark defaults (`#bfbfbf`) and updated notifications background to the official Claude snackbar color (`#323232`).

## [1.0.8] - 2026-07-15

### Changed
- Accents & Borders: Swapped out the Claude Orange (`#D77757`) for Claude Blue (`#6A9BCC`) on various UI borders, active panel titles, input options, and list highlights for a cooler, calmer aesthetic.
- Notifications: Lightened the notification background to `#323232` and removed the toast border.
- Terminal: Changed terminal cursor color to a neutral grey (`#bfbfbf`).

## [1.0.7] - 2026-07-13

### Changed
- Global Typography: Refined the primary text color (foreground) across the entire theme to `#EAECF0` for a crisp, natural contrast.
- Title Bar: Softened the menu text color (File, Edit, View, etc.) to `#C3C2B7` to blend smoothly into the dark window frame.

## [1.0.6] - 2026-07-11

### Added
- Sticky Scroll: Added a subtle bottom border (`#30302E`) to visually separate sticky function headers from the main code.

### Changed
- Unified Outer Frame: Darkened the Activity Bar, Status Bar, Title Bar, and Tab Bar to a uniform deep dark color (`#141413`).
- Command Palette: Updated the quick input background to `#2c2c2a`.
- Breakpoints: Changed breakpoint indicator from soft red to a striking classic red (`#E51400`).

### Fixed
- IntelliSense Readability: Fixed an issue where matched search text disappeared when a suggestion was selected by explicitly defining focus highlight colors (`#FBBC04`).

## [1.0.5] - 2026-07-09

### Changed
- Explorer Pane: Dimmed file names and sidebar text to `#C3C2B7` to reduce distraction while coding.
- UI Contrast: Updated remaining black text inside orange/blue badges and remote status bars to off-white (`#F8F8F6`) for perfect readability.

### Fixed
- Status Bar: Explicitly set the "no folder open" status bar color to `#181817`, overriding VS Code's default purple (`#68217A`).

## [1.0.4] - 2026-07-09

### Changed
- Global Typography: Softened pure white (`#FFFFFF`) to off-white (`#F8F8F6`) across all code syntax, UI text, and badges to reduce eye strain.
- Hover Styles: Deepened hover backgrounds for lists, settings, and the status bar (now `#42423F` and `#323233`).
- Sidebar & Badges: Replaced all orange highlights, buttons, and badges in the Side Bar with Claude Blue (`#264F78`) featuring high-contrast white text.
- Debug Status Bar: Improved readability during debugging by explicitly setting the status bar background to Claude Blue (`#264F78`) with crisp white text.
- Description.
- Debug Toolbar Icons: Mapped debug actions to specific Claude palette colors (Yellow for Continue/Pause/Step Out, Green for Step Over, Blue for Step Into).
- Notifications: Darkened notification pop-up backgrounds to `#1D1D1C` with a softer `#C3C2B7` text color.
- Integrated Terminal: Updated the terminal background color to `#1D1D1C`.

## [1.0.3] - 2026-07-08

### Fixed
- Changed the logo.

## [1.0.2] - 2026-07-08

### Fixed
- Changed font from bold to normal.

## [1.0.1] - 2026-07-08

### Added
- Initial release
- Full syntax highlighting mapped from the Claude Code CLI palette
- Editor chrome (tabs, sidebar, status bar, panels, minimap)
- Git decorations (added, modified, deleted, conflicted)
- Diagnostics (errors, warnings, hints)
- Integrated terminal theming
