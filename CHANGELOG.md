# Changelog

## [Unreleased]

## [0.49.0] - 2026-12-08

### Added
- `ks-panel-dashed`, beside `ks-panel`, draws the panel's border dashed in violet 600, and violet 400 on a dark page, and changes nothing else about the panel.
- `ks-panel-dashed` comes after `ks-panel-shaded` and before `ks-panel-selected`, so a shaded dashed panel shows the violet border and a selected one shows the selected border.
- `ks-badge-violet`, beside `ks-badge`, draws a badge in violet 100 and 700, and in violet 900 at half strength and violet 400 on a dark page.
- `--ks-color-violet-100`, `-400`, `-600`, `-700` and `-900` set the violet shades, defaulting to Tailwind's violet.

## [0.48.0] - 2026-11-28

### Added
- `ks-panel-header-sm` on a panel's title row draws its `ks-card-title` at 15px and its `ks-heading-note` at 15px in the text colour and the strong weight, in light and dark mode.
- `ks-caption-result`, beside `ks-caption` and `ks-caption-normal-case`, draws a result line at 13px in the secondary text colour, and each `b` in it in the text colour and the strong weight, in light and dark mode.
- `ks-stacked-bar-legend-above`, beside `ks-stacked-bar-legend`, draws a legend above the bar with no space above it and 2 spacing units between it and the bar.

### Fixed
- A value in `ks-value-list-compact` stays on one line and keeps its full width, so a narrow row wraps its label instead of breaking the value inside a number.
- A tab in `ks-tab-bar-text-underline` draws no text underline under its label, even in a host that underlines every link, so only the active tab is underlined.
- The `ks-text-button` inside `ks-panel-action` draws no underline, so a panel's top-right action reads as plain muted text.
- A select drawn with `ks-input`, including one in `ks-form-compact`, keeps 10 spacing units of padding on its right, so its text stops before the dropdown arrow on a narrow screen.

## [0.47.0] - 2026-11-28

### Added
- `ks-value-list-compact` draws a value list as a compact result list: each label takes its natural width, each value is drawn in the strong weight at the right end of its row, and no line is drawn between rows.
- `ks-tab-bar-text-underline`, beside `ks-tab-bar-underline`, draws the tabs in 14px text and the active tab's label and underline in the text colour, in the heading weight.
- `ks-panel-action` pulls the row holding a panel's top-right text button 1.5 spacing units into the panel's top and right padding, and pads its `ks-text-button` so the button is easier to tap.
- `ks-stat-card-value-sm`, beside `ks-stat-card-value`, draws a stat card's value at 22px in the heading weight.
- `ks-form-compact` draws a form's field labels in extra small text and its inputs, selects and input groups with less padding and smaller corners.

## [0.46.0] - 2026-11-27

### Added
- `ks-fill-teal`, `ks-fill-orange`, `ks-fill-blue` and `ks-fill-amber` fill an element's background in that tone's colour and draw its text in the colour that sits on it, in light and dark mode.
- The fill tones come after `ks-progress-bar`, so a progress bar given a tone is filled in the tone's colour.
- `--ks-color-fill-teal`, `--ks-color-fill-orange`, `--ks-color-fill-blue` and `--ks-color-fill-amber` set the four fill colours, each with a `-dark` partner, and `--ks-color-on-fill-amber` sets the text colour on the amber fill.
- `ks-stacked-bar` and its parts draw a bar split into segments half a spacing unit apart, the amount inside each segment, a tooltip drawn as an overlay, and a legend under the bar.
- A stacked bar segment reached by the keyboard draws a focus ring in the text colour twice the border width.
- `ks-status-line` and `ks-status-icon` draw 13px text after a round icon whose check or cross is in the on-fill colour.
- `ks-status-icon-pass` and `ks-status-icon-fail` fill the icon in `--ks-color-pass` or `--ks-color-fail`, which default to `#0aac23` and `#dc3c3d`.
- `ks-panel-shaded` fills a panel with `--ks-color-shaded` and draws its border in the same colour, defaulting to surface 100 and to surface 800 on a dark page.
- `ks-panel-selected` outlines a panel in the selected border colour, and comes after `ks-panel-shaded` so a shaded panel that is selected shows the outline.
- `ks-value-list-key` draws a value list row's value in large text without making the row a total.
- `ks-input-group` draws an input's border, background, corners and focus ring around a field and its short prefix or suffix text.
- `ks-input-grouped` drops an input's own border and focus ring inside an input group and draws its digits at equal widths.
- `ks-input-addon` draws a field's prefix or suffix in small muted text.

## [0.45.0] - 2026-11-18

### Added
- `ks-table-compact` gives a table cell or header 2.5 spacing units of padding on each side and 2 above and below, and comes after the first, middle and last cell and header classes so its padding wins over theirs.

## [0.44.0] - 2026-11-18

### Added
- `ks-label-caps` draws the small-capitals look of `ks-caption` on another component's label, and comes after every other class so it overrides that label's own size, weight and colour.
- `ks-chip-row` lays chips side by side with 2 spacing units between them.
- `ks-chip` draws a summary chip with centred extra small text, corners rounded at the control radius and an equal share of its row, and breaks a long word rather than running past the screen.
- `ks-chip-neutral`, `ks-chip-success`, `ks-chip-danger`, `ks-chip-warning` and `ks-chip-info` give a chip the tinted background and text colours of the badge of that tone, in light and dark mode.

## [0.43.0] - 2026-11-17

### Added
- `--ks-value-list-reach` sets how far `ks-value-list-row-current` reaches past the other rows on each side, defaults to 4 spacing units, and is set by `ks-card-body` to its own side padding at each width.

### Fixed
- `ks-value-list-row-current` inside `ks-card-body` reaches the card's edges from the small breakpoint up, where it stopped 2 spacing units short.
- The line above `ks-value-list-row-current` is as wide as the lines between the other rows, where it was 8 spacing units wider.

## [0.42.0] - 2026-11-17

### Added
- `ks-metric-card-compact`, beside `ks-metric-card`, pads a compact stat card by 2 spacing units and rounds its corners at the surface radius.
- `ks-stat-card-value-compact`, beside `ks-stat-card-value`, sets a compact stat card's value straight under its label, leaves 1.5 spacing units before the change or note beside it, and keeps that change or note level with the value.
- `ks-caption-normal-case`, beside `ks-caption`, draws a small muted line in the case it was written, with letters spaced normally, in the normal weight, and its links in the link colour.

## [0.41.0] - 2026-11-16

### Changed
- `ks-value-list-row-current` leaves 16px between the accent bar and the row's text and 16px after the text on the right, and reaches 16px past the other rows on each side so its text stays in line with theirs.

## [0.40.0] - 2026-11-16

### Added
- `--ks-color-text-code-dark` holds the code block's text on a dark page, and defaults to `--color-surface-100`.

### Changed
- `ks-code-block` is drawn light grey with dark text on a light page, so `--ks-color-code` now defaults to `--color-surface-100` and `--ks-color-text-code` to `--color-surface-900`.
- `ks-diff-removed` draws its text in danger 800 and `ks-diff-added` in success 800 on a light page, so both read against their pale fills.
- `ks-diff-removed` and `ks-diff-added` keep the code block's light text on a dark page.

## [0.39.0] - 2026-11-16

### Added
- `ks-tab-bar-pills` draws a tab row as small outlined pills with 12px text and 6px between them, outlines the active pill in the accent colour, and leaves 10px under the row.
- `ks-tab-bar-underline` draws a tab row as plain 13px text over a line under the whole row, underlines the active tab in the accent colour, and leaves 16px under the row.
- `ks-tab-count` draws a tab's count as plain muted text after its label.
- `--ks-color-tab-underline-fill` holds the active tab's background in the underlined tab row, and defaults to transparent.

## [0.38.0] - 2026-11-16

### Added
- `ks-bar-chart-bar-group-1` to `ks-bar-chart-bar-group-5` fill a bar in its group's colour, fading from grey for the oldest group to the first chart colour for the newest.
- `--ks-color-bar-group-1` to `--ks-color-bar-group-5` hold those colours, each with a dark page partner.

## [0.37.0] - 2026-11-15

### Added
- `ks-card-warning` draws a card's whole border in the warning colour, warning 400 on a light page and warning 700 on a dark page.
- `ks-card-meta` draws a line in the border colour above a card's meta line, with two spacing units between the line and the text.

## [0.36.0] - 2026-11-15

### Added
- `ks-value-list-row-current` marks a link list's current row with the accent tint across the whole row and a left bar in the accent colour, as wide as the new `--ks-border-width-current` look variable, which defaults to 3px.

## [0.35.0] - 2026-11-15

### Added
- `ks-timeline-waiting` colours a step's waiting bar from its own look variables, which default to the light warning colour and the dark warning colour in dark mode.

### Changed
- `ks-timeline-queued` defaults to the strong border colour in light and dark mode, a neutral grey, so queued time no longer looks like a waiting bar.

## [0.34.0] - 2026-11-13

### Added
- `ks-timeline-track`, `ks-timeline-bar` and `ks-timeline-queued` colour a timeline's track, a try's bar and the time a try spent queued, in light and dark mode, from their own look variables.
- `ks-timeline-failed` colours a failed try's bar in the danger colour, in light and dark mode.
- `ks-status-dot` draws a small round mark, and `ks-status-dot-neutral`, `-success`, `-danger`, `-warning` and `-info` colour it like the text of the badge of that state, in light and dark mode.
- `ks-diff-removed` and `ks-diff-added` give a removed line a light danger background and an added line a light success background, in light and dark mode.
- `ks-bottom-action` fixes a page's main action to the bottom of a small screen above the safe area, in the bottom nav's colours.
- On a page with the bottom nav, `ks-bottom-action` sits directly above it, at the height `--ks-bottom-nav-height` gives.

## [0.33.1] - 2026-11-11

### Fixed
- `ks-bottom-nav-item` can shrink narrower than its label's longest word, and `ks-bottom-nav-label` breaks a word too long for its tab onto the next line and centres each line, so a bar of five tabs with long labels fits a 390 pixel screen.

## [0.33.0] - 2026-11-11

### Added
- `ks-link` draws a text link in small text in the link colour, and in the link hover colour under the pointer, in light and dark mode.
- `ks-text-button` draws a button as small, underlined, muted text that turns to the text colour under the pointer, in light and dark mode.
- `ks-caption-link`, worn beside `ks-caption`, draws the caption in the link colour with two spacing units under it, as the label above a quiz question.
- `ks-radio-card-value` draws an answer's value on a radio card as small uppercase link-coloured text inside a thin tinted border.
- `ks-radio-card-block` leaves three spacing units between a full-width radio card's value and its label, and draws its border in the hover border colour under the pointer.
- `ks-fact` draws a fact as small muted text on the raised colour inside a bordered, rounded box, and `ks-facts` spaces a row of facts and leaves room under it.

## [0.32.1] - 2026-11-11

### Fixed
- `ks-panel`, `ks-paragraph`, `ks-value-list-value` and `ks-page-header-subtitle` break a word longer than their line, such as a file path or a web address, onto the next line, so it no longer makes the page wider than a phone screen. Text with spaces still breaks between words.

## [0.32.0] - 2026-11-10

### Changed
- `ks-button-secondary` is drawn on the surface colour with its label in the text colour and an outline inside its edge, in light and dark mode, so a secondary button no longer looks disabled beside a primary button, and it stays the height of a primary button. A look file that sets `--ks-color-neutral`, `--ks-color-neutral-hover` or `--ks-color-on-neutral` still sets them.
- A disabled `ks-button-secondary` is drawn at half opacity with the not-allowed cursor, so it looks different from an enabled one.

### Added
- `--ks-color-neutral-border` and `--ks-color-neutral-border-dark` set the secondary button outline colour, and default to the control border colour.

## [0.31.0] - 2026-11-10

### Added
- `ks-table-phone-list-cell` gives a table cell 12px of left padding on phone-width screens, over the left padding of the first, middle and last cell and header classes, so every field of a table row shown as a card on a phone starts at the same left edge, and it changes nothing on wider screens.

## [0.30.0] - 2026-11-06

### Added
- The `hotwire-native` and `not-hotwire-native` variants style an element only inside or only outside a page whose `html` element has the `hotwire-native` class, so a host no longer defines them itself.

## [0.29.0] - 2026-11-05

### Added
- `ks-empty-state` pads an empty state above and below and spaces its title, message and action apart.
- `ks-table-row-danger`, `ks-table-row-warning`, `ks-table-row-success` and `ks-table-row-info` tint every cell of a table row in that colour, over each cell's own fill, in light and dark mode, using the same colours as the badge of the same name.

## [0.28.0] - 2026-10-30

### Added
- `ks-table-row-current` tints every cell of a table row in the accent tint, over each cell's own fill, so the row stands out in light and dark mode, including in a locked first column.

## [0.27.0] - 2026-10-29

### Added
- A `ks-menu-option` marked `aria-selected="true"` is drawn like one under the mouse, in light and dark mode, so the option a keyboard highlights can be seen.

## [0.26.0] - 2026-10-22

### Fixed
- `ks-input` text is 16px on phone-width screens, so Safari on iPhone no longer zooms into a field when it is tapped, and it stays 14px on wider screens.
- Pages no longer zoom on a quick double tap on a phone, and pinch to zoom still works.

## [0.25.0] - 2026-10-15

### Added
- `ks-metric-plain` draws a stat as a plain figure, padded by the theme's spacing with no card border or background.
- `ks-stat-card-note` draws a stat's note just under its value in the muted text colour.
- `ks-stat-card-fallback` draws the fallback a stat shows when its value is missing in the muted text colour.

## [0.24.0] - 2026-10-15

### Changed
- Dark colours, including every `dark:` class, apply on screens only, so a page in dark mode prints in its light colours on white paper.
- The `html` element tells the browser a page's mode on screens only, so the browser's own default text prints dark.

## [0.23.0] - 2026-10-15

### Fixed
- An element inside a `data-theme="light"` or `data-theme="custom"` wrapper no longer takes the `dark:` styles when an element above that wrapper is `data-theme="dark"`, so a light preview drawn on a dark page stays light.

## [0.22.0] - 2026-10-15

### Added
- `ks-bar-chart-bar` fills a bar chart's bars in the first chart colour, and `ks-bar-chart-bar-shaded` draws a bar faded.
- `ks-bar-chart-grid` draws a bar chart's grid lines in the border colour.
- `ks-bar-chart-text` draws a bar chart's axis and bar labels small and muted, and `ks-bar-chart-value` draws the value shown on a bar small in the text colour.

## [0.21.0] - 2026-10-15

### Changed
- The `html` element tells the browser a dark page is dark, and lets the browser follow the device on a page that follows the device, so a page left on the default background turns dark with dark mode instead of showing light text on a white page.

## [0.20.0] - 2026-10-15

### Added
- `ks-value-list-row`, `ks-value-list-label`, `ks-value-list-note` and `ks-value-list-value` draw rows of a label and its value, with a line between rows, a muted note under the label and digits of equal width.
- `ks-value-list-end` on the list pushes each value to the right end of its row and aligns it right, as amounts in a ledger are.
- `ks-value-list-total` draws a row in the strong weight with its label in the text colour, for a total.

## [0.19.0] - 2026-10-15

### Added
- `ks-heading` draws a heading in the heading font, heading weight and text colour, and `ks-heading-sm`, `ks-heading-md` and `ks-heading-lg` set its size.
- `ks-heading-row` and `ks-heading-note` place a short muted note at the right end of a heading's row.
- `ks-caption` draws small, uppercase, widely spaced muted text for placing above a title or figure.
- `ks-paragraph` draws running text in the text colour with relaxed line spacing.

## [0.18.0] - 2026-10-15

### Added
- `--ks-color-page` and `--ks-color-on-page` and their `-dark` partners set the `html` element background and text, defaulting to transparent and the browser text colour so a page looks as it did.
- `--ks-color-on-accent`, `--ks-color-on-neutral` and `--ks-color-on-danger` and their `-dark` partners set the primary, secondary and danger button labels, defaulting to `--ks-color-on-fill`.
- `--ks-color-on-overlay` and its `-dark` partner set the text of the dialog, action menu and colour picker, defaulting to the colour each inherits.
- `--ks-color-on-overlay-muted` and its `-dark` partner set the text of the radio card and stat card disclosures, defaulting to `--ks-color-text-secondary`.
- `--ks-color-on-surface` and its `-dark` partner set the text of the menu, defaulting to the colour it inherits.
- `--ks-color-on-hover` and its `-dark` partner set the text of a hovered settings link and tab, defaulting to `--ks-color-text`.
- `--ks-color-on-hover-muted` and its `-dark` partner set the text of a hovered menu option, menu move button and copy button, defaulting to `--ks-color-text-label`.
- The `body` element reads `--ks-font-body` for its font, which still defaults to `inherit` so the page keeps its font.
- `--ks-font-heading` sets the page, page header, section, card, modal and navbar title font, defaulting to `--ks-font-body`.
- `--ks-font-mono` holds a theme's mono font, defaulting to the font list Tailwind gives code, and code keeps reading Tailwind's `--default-mono-font-family`, which a theme writer sets from it.
- `--ks-letter-spacing` sets the `body` element letter spacing, defaulting to `normal`.

## [0.17.0] - 2026-10-14

### Added
- `--ks-color-chart-1` to `--ks-color-chart-5` and their `-dark` partners give charts five series colours, chart 1 from the accent and charts 2 to 5 teal, amber, violet and rose, which a look or palette can replace.

## [0.16.0] - 2026-10-13

### Added
- `ks-sidebar-group-tabs` draws a rounded border in the nav border colour around an open sidebar group's links, inset under the group label, light and dark.
- Each sidebar tab after the first inside `ks-sidebar-group-tabs` has a dividing line above it in the nav border colour, light and dark, while a tab outside any group has none.
- Each `ks-nav-item` after the first inside `ks-nav-dropdown-menu` has a dividing line above it in the nav border colour, light and dark.

## [0.15.0] - 2026-10-10

### Added
- `ks-sidebar-logo` gives the sidebar's logo its own padding and removes its underline.

### Fixed
- The sidebar's tabs show no underline whatever the host's link styles, each tab takes the same height, and groups are spaced apart.
- The current sidebar tab is marked by a straight bar along its edge, visible in light and dark.
- The sidebar draws a border on the side that faces the page content, so it stands apart from a page of the same colour.

### Changed
- `ks-sidebar-group-label` works as the label of a group that opens and closes: it hides the browser's disclosure triangle, shows a pointer, puts a caret at its far edge that turns when the group is open, and shows the group holding the current tab in the nav active colour, light and dark.

## [0.14.0] - 2026-10-10

### Added
- `ks-sidebar`, `ks-sidebar-group-label` and `ks-sidebar-tab` style a vertical navigation panel, its group labels and its tabs, with the current tab marked by `active`, in the nav colours, the spacing setting and the control radius, light and dark.

## [0.13.0] - 2026-10-07

### Added
- `ks-table-toolbar` leaves a gap between a data table and the row above it that holds its Columns menu.

## [0.12.0] - 2026-10-07

### Added
- `ks-page-back` and `ks-breadcrumbs` leave space between a page's desktop Back link or breadcrumbs and the content under them, and keep the Back link close above the breadcrumbs.

## [0.11.0] - 2026-10-06

### Changed
- `ks-menu-checkbox` is larger, with a heavy outline and an accent-coloured tick, so a ticked and an empty box read apart at a glance.

### Added
- `ks-table-header-locked` and `ks-table-cell-locked` give a locked table cell the table head's or body's background in light and dark themes, and an edge on its right side.
- `ks-menu-option-hidden` greys the name of a column the Columns menu has hidden.
- `ks-menu-move` styles the Columns menu's up and down buttons, fading a button that cannot move its column.

## [0.10.0] - 2026-10-06

### Added
- Classes and colour roles for the joined funnel: the space between its words and its shape, and the neutral band between steps with its percent label.

## [0.9.0] - 2026-10-01

### Added
- A breakdown sets its amounts out as an equation: right-aligned in one column, labels beside them, and the total below a theme-coloured rule.
- An info popup wraps its text even inside a table and is never wider than the screen.

## [0.8.0] - 2026-09-30

### Added
- A radio card's info button and the panel holding its info, styled like the stat card's info button and panel, in light and dark mode.

## [0.7.1] - 2026-09-28

### Fixed
- Grid gaps, form spacing, the theme toggle and colour picker spacing, the settings link chevron and page titles apply on wide screens again, where 0.7.0 applied them only below 1024px.

## [0.7.0] - 2026-09-28

### Changed
- Near-duplicate colour roles now default to one base role each, so a look recolours every component that shares a purpose by setting one variable. Every role still exists, so a look that sets one on its own still applies.
- The base text, muted text, secondary text, label, icon, border, strong border, surface, overlay and hover roles draw from the surface scale instead of gray and zinc, so keystone_ui-colors' per-account palette reaches every component.

### Upgrading
- Components that drew gray shades now draw the matching surface shade, which defaults to zinc, so their grays turn slightly more neutral.
- On a dark page the dialog title, table header, radio card label and checkbox row label turn white instead of light gray.
- On a dark page inputs and menu triggers get a zinc 600 border instead of zinc 700, the table head and body match the surface and hover backgrounds, the line between table rows matches the border colour, and the copy button and settings link hover match the menu hover.
- The radio card hint turns surface 400 on a dark page instead of gray 400.
- The custom theme mode blends gray and zinc, so it no longer changes the colours these roles draw.

## [0.6.0] - 2026-09-28

### Added
- The test suite fails, naming the class and value, when a `ks-` class holds a fixed colour, radius, weight, shadow, border or spacing value.
- The test suite fails, naming the variable, when a `ks-` class reads a `--ks-` variable that has no default.
- Classes for the grid's gaps, form and form field spacing, the theme toggle's gap, the colour picker's label spacing, the settings link's arrow colour and the form and show page title, so keystone_ui's remaining components can move their spacing and colours onto `--ks-` variables.

### Changed
- Every `ks-` class takes its colours, corner radius, font weight, border widths, margins and padding from `--ks-` variables, including the input focus ring and placeholder, the disabled input, the checkbox, field hints and errors, page and section spacing, section actions, card links, the alert dismiss button and badges. Nothing changes on screen until a variable is set.
- `--ks-font-body` defaults to `inherit`, so a button keeps the page's font as before.

## [0.5.0] - 2026-09-27

### Added
- Panels, cards, inputs, labels, hints, alerts, badges, pages, sections and page headers take their colours, corner radius, title weight and padding from `--ks-` variables, and look the same until a variable is set.
- Alerts and badges take their colours from a shade scale per status, which a look can set.
- Panel radius, padding and shadow classes that read the same variables, for keystone_ui's panel to render.
- Classes for the dialog, action menu, column picker and multi select menus, copy button, theme toggle, checkbox row, radio card, option card, file upload and colour picker, which draw what those components draw today from `--ks-` variables.
- Classes for the stat card, chart card, card link, call to action banner, feature grid, hero, data table, code, accordion, disclosure, tab switcher, progress, funnel, bucket, pipeline and swipe deck, which draw what those components draw today from `--ks-` variables.
- The funnel's five step colours and the bucket's over-goal colours are colour roles a look can set.
- Classes for the bottom nav, nav dropdown, nav item, navbar title, mobile header and settings link, which draw from `--ks-` variables and have visible colours in a host that sets none.
- The navigation colours read the old `--base-*` variables first, so a host that set them keeps its nav colours.

## [0.4.0] - 2026-09-27

### Added
- Buttons take their corner radius, font, label weight, border width, padding and colours from `--ks-` variables, so a host restyles every button by setting those variables. Buttons look the same until a variable is set.

## [0.3.0] - 2026-09-24

### Added
- A page marked custom is drawn from a background colour and a text colour, and stays light when the operating system is dark.

## [0.2.0] - 2026-09-15

### Added
- Shared classes for keystone_ui's page, page header, section, card, alert and badge, matching how keystone_ui styles those components today.

## [0.1.2] - 2026-09-14

### Fixed
- A host app that ran its Tailwind build with keystone_ui-styles 0.1.0 no longer keeps `app/assets/builds/tailwind/keystone_ui_styles.css` after upgrading. The gem deletes that file when the host app boots, and leaves the folder's other files alone.

### Upgrading
- No manual step. The 0.1.1 advice to run `rails tailwindcss:clobber` did not remove this file, and deleting it by hand is no longer needed.

## [0.1.1] - 2026-09-14

### Fixed
- Host apps no longer get a generated `app/assets/builds/tailwind/keystone_ui_styles.css`. With `stylesheet_link_tag :app`, that file made the browser request a path inside the installed gem and raise a routing error.

### Added
- `KeystoneUi::Styles.tailwind_file` returns the path of the Tailwind file.

### Upgrading
- Delete a leftover `app/assets/builds/tailwind/keystone_ui_styles.css`, or run `rails tailwindcss:clobber` once.

## [0.1.0] - 2026-09-14

Initial release.

- Color variables for the accent and surface scales.
- Light and dark mode that follows the operating system unless the page sets `data-theme`.
- Button, panel and form field classes.
- A Rails engine so tailwindcss-rails compiles the entry file in host apps.
