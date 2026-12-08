# keystone_ui-styles

Shared CSS for [keystone_ui](https://github.com/DYB-Development/keystone_ui) and
keystone_ui-react: keystone's color variables, its light and dark mode, and the
classes for buttons, panels and form fields.

Host apps do not install this gem directly. keystone_ui depends on it and brings it
into the host's Tailwind build.

## Requirements

- Rails 7.0 or later
- [tailwindcss-rails](https://github.com/rails/tailwindcss-rails) 4 or later

## How a host gets it

keystone_ui imports keystone_ui-styles into the host's Tailwind build through the
`keystone_source.css` file it writes at boot. A host imports nothing for
keystone_ui-styles itself.

A gem that needs the file directly can read its path from
`KeystoneUi::Styles.tailwind_file`.

## Colors

`--color-accent-50` to `--color-accent-950` default to Tailwind's blue, and
`--color-surface-50` to `--color-surface-950` default to zinc. keystone_ui-colors
overrides these variables on the page, and every class below reads them.

## Light and dark mode

A page follows the operating system's setting. Setting `data-theme` on the `html`
element overrides it:

```html
<html data-theme="dark">   <!-- always dark -->
<html data-theme="light">  <!-- always light -->
<html data-theme="custom"> <!-- drawn from a background and a text colour -->
<html>                     <!-- follows the operating system -->
```

The `dark:` variant in the host's own Tailwind classes follows the same rule, and
a custom page never takes it.

Dark mode applies on screens only. A dark page prints in its light colours, so a
printed page or a PDF always has dark text on white paper.

On a custom page, white is `--color-custom-background`, and every `gray-*` and
`zinc-*` shade is a blend of `--color-custom-text` into that background, from 3%
at shade 50 to 100% at shade 950. They default to white and `#18181b`, and
keystone_ui-colors sets them from the colours a user picks.

## Look variables

The classes below read these variables, so a host restyles every component that
renders them by setting the variables in a plain `:root` rule in its own
stylesheet. The defaults sit in Tailwind's base layer, so a `:root` rule outside
any layer overrides them wherever it is imported.

| Variable | Sets | Default |
|---|---|---|
| `--ks-radius-control` | Button corner radius, and three quarters of it for inputs | `--radius-lg` |
| `--ks-radius-surface` | Card and panel corner radius, and three quarters of it for alerts | `--radius-lg` |
| `--ks-shadow-surface` | Panel shadow | `--shadow-sm` |
| `--ks-font-body` | Page body and button font family | `inherit`, so the page and its buttons keep the font they have |
| `--ks-font-heading` | Page, page header, section, card, modal and navbar title font family | `--ks-font-body` |
| `--ks-font-mono` | The theme's mono font, which no class reads: code takes its font from Tailwind's `--default-mono-font-family`, and keystone_ui-preferences' theme writer sets that from `--ks-font-mono` when a theme names a mono font | The font list Tailwind gives code |
| `--ks-letter-spacing` | Page body letter spacing | `normal` |
| `--ks-font-weight-strong` | Button label weight | `--font-weight-semibold` |
| `--ks-font-weight-heading` | Section, card and alert title weight, and one step heavier for page titles | `--font-weight-semibold` |
| `--ks-border-width-control` | Button border width | `0px` |
| `--ks-spacing` | The unit every button, input, page, card, alert and panel padding is a multiple of | `--spacing` |
| `--ks-color-accent`, `--ks-color-accent-hover` | Primary button fill, and on hover | `--color-accent-600`, `--color-accent-500` |
| `--ks-color-neutral`, `--ks-color-neutral-hover` | Secondary button fill, and on hover | `--ks-color-surface`, `--ks-color-hover` |
| `--ks-color-neutral-border` | Secondary button outline, drawn inside its edge at `--ks-border-width` | `--ks-color-border-control` |
| `--ks-color-danger`, `--ks-color-danger-hover` | Danger button fill, and on hover | `--color-red-600`, `--color-red-500` |
| `--ks-color-on-fill` | The label colour the primary and danger button label colours default to | `--color-white` |
| `--ks-color-on-accent`, `--ks-color-on-danger` | Primary and danger button label | `--ks-color-on-fill` |
| `--ks-color-on-neutral` | Secondary button label | `--ks-color-text` |
| `--ks-color-surface` | Panel, card and input background | `--color-white`, and `--color-surface-900` on a dark page |
| `--ks-color-border` | Panel and card border, and the line above a card's meta line | `--color-surface-200` |
| `--ks-color-border-control` | Input border | `--color-gray-300` |
| `--ks-color-text` | Input text and page, section and card titles | `--color-surface-900` |
| `--ks-color-text-label` | Field labels | `--color-surface-700` |
| `--ks-color-text-muted` | Hints, subtitles and card summaries | `--color-surface-500` |
| `--ks-border-width` | Border and ring width of menus, dialogs, form controls and cards, doubled for radio and option cards and the file drop zone | `1px` |
| `--ks-border-width-current` | Width of the accent bar on a current link list row's left edge | `3px` |
| `--ks-value-list-reach` | How far a current link list row reaches past the other rows on each side, and the padding it leaves back so its text stays in line with theirs; `ks-card-body` sets it to its own side padding | 4 spacing units |
| `--ks-shadow-overlay` | Menu, dialog and colour picker shadow | `--shadow-lg` |
| `--ks-font-weight-medium` | Copy button, checkbox row and radio card label weight | `--font-weight-medium` |
| `--ks-color-overlay` | Dialog, action menu, copy button and colour picker background | `--color-white` |
| `--ks-color-on-overlay` | Dialog, action menu and colour picker text | `currentcolor`, so each keeps the text colour it inherits |
| `--ks-color-on-overlay-muted` | Radio card and stat card disclosure text | `--ks-color-text-secondary` |
| `--ks-color-on-surface` | Menu text | `currentcolor`, so it keeps the text colour it inherits |
| `--ks-color-backdrop` | The dimmed page behind a dialog | Black at 60% |
| `--ks-color-text-heading` | Dialog title | `--color-gray-900` |
| `--ks-color-close`, `--ks-color-close-hover` | Dialog close button, and on hover | `--color-gray-400`, `--color-gray-600` |
| `--ks-color-ring` | Action menu outline | Black at 5% |
| `--ks-color-hover` | Menu option on hover | `--color-gray-50` |
| `--ks-color-hover-raised` | Copy button on hover | `--color-gray-50` |
| `--ks-color-border-strong` | Copy button, menu checkbox, colour swatch and file drop zone border | `--color-gray-300` |
| `--ks-color-focus` | Checkbox focus ring | `--color-accent-500` |
| `--ks-color-border-choice` | Checkbox row box border | `--color-surface-300` |
| `--ks-color-text-choice`, `--ks-color-text-choice-muted` | Checkbox row label and hint | `--color-surface-900`, `--color-surface-500` |
| `--ks-color-selected-border`, `--ks-color-selected` | Chosen radio card, option card and active drop zone border, and the chosen radio card background | `--color-accent-500`, `--color-accent-50` |
| `--ks-color-text-option`, `--ks-color-text-option-muted` | Radio card label and hint | `--color-gray-900`, `--color-surface-500` |
| `--ks-color-drop-active` | File drop zone background while a file is dragged over it | `--color-accent-50` |
| `--ks-color-icon` | File upload icon | `--color-gray-400` |
| `--ks-color-text-secondary` | File upload prompt | `--color-gray-600` |
| `--ks-color-link`, `--ks-color-link-hover` | File upload browse link, and on hover | `--color-accent-600`, `--color-accent-500` |

| `--ks-radius-pill` | Progress bar, hero badge and swipe button corners | Fully rounded |
| `--ks-color-hover-border` | Link card and feature card border on hover | Accent 500 at 50% |
| `--ks-color-tint`, `--ks-color-tint-border` | Feature icon, hero badge, active tab, current table row and current link list row background, and the hero badge border | Accent 500 at 10% and 20% |
| `--ks-color-tab-underline-fill` | The active tab's background in the underlined tab row | Transparent |
| `--ks-color-border-subtle` | Call to action, feature card, code, accordion and disclosure border | `--color-surface-200` |
| `--ks-color-fill-muted` | Call to action and code caption background | `--color-surface-50` |
| `--ks-color-raised` | Feature card background | `--color-white` |
| `--ks-color-text-display`, `--ks-color-text-display-muted` | Marketing titles and values, and their subtitles | `--color-surface-900`, `--color-surface-500` |
| `--ks-color-text-body` | Accordion and disclosure body text | `--color-surface-600` |
| `--ks-color-icon-soft` | Disclosure icon | `--color-surface-400` |
| `--ks-color-track`, `--ks-color-meter` | Progress track, and the progress bar, funnel accent step and bucket fill | `--color-surface-200`, `--color-accent-500` |
| `--ks-color-text-meter-label` | Progress and funnel labels | `--color-surface-700` |
| `--ks-color-timeline-track`, `--ks-color-timeline-bar`, `--ks-color-timeline-queued` | A timeline's track, a try's bar, and the time a try spent queued | `--ks-color-track`, `--ks-color-meter`, `--ks-color-border-strong`, and `--ks-color-track-dark`, `--ks-color-meter`, `--ks-color-border-strong-dark` on a dark page |
| `--ks-color-timeline-waiting` | A timeline's waiting bar, for a step still waiting | `--ks-color-warning-300`, and `--ks-color-warning-700` on a dark page |
| `--ks-color-funnel-accent`, `-sky`, `-violet`, `-amber`, `-rose` | The five funnel step colours | The matching Tailwind 500 shade |
| `--ks-color-funnel-band`, `--ks-color-text-funnel-band` | The joined funnel's band between steps and its percent | `--color-surface-800`, `--color-white`, and `--color-surface-100`, `--color-surface-900` on a dark page |
| `--ks-color-chart-1` to `--ks-color-chart-5` | The five chart series colours, for a chart to read | `--color-accent-600`, then teal, amber, violet and rose at Tailwind's 600 shade, and `--color-accent-400`, then the same four at Tailwind's 400 shade, on a dark page |
| `--ks-color-bar-group-1` to `--ks-color-bar-group-5` | The five bar group fills, oldest group first | `--color-surface-300` mixed toward `--ks-color-chart-1` in quarter steps, ending at `--ks-color-chart-1`, and `--color-surface-600` mixed toward `--ks-color-chart-1-dark` the same way on a dark page |
| `--ks-color-over-goal`, `--ks-color-over-goal-warning` | Bucket fill over its goal | `--color-green-500`, `--color-amber-500` |
| `--ks-color-table-head`, `--ks-color-table-body`, `--ks-color-divider` | Table head and body background, and the line between rows | `--color-gray-50`, `--color-white`, `--color-gray-200` |
| `--ks-shadow-surface-dark` | Table shadow on a dark page | None |
| `--ks-color-code`, `--ks-color-text-code` | Code block background and text | `--color-surface-100`, `--color-surface-900`, and `--color-black`, `--color-surface-100` on a dark page |
| `--ks-color-pipeline`, `--ks-color-pipeline-box`, `--ks-color-pipeline-border` | Pipeline and box background, and their border | `--color-surface-800`, `--color-surface-900`, `--color-surface-700` |
| `--ks-color-text-on-dark`, `--ks-color-pipeline-muted`, `--ks-color-pipeline-label`, `--ks-color-pipeline-amber` | Pipeline title, subtitle, box label and amber count | `--color-white`, `--color-surface-400`, `--color-surface-500`, `--color-amber-400` |
| `--ks-color-nav`, `--ks-color-nav-border` | Bottom nav, desktop nav menu and sidebar background, and the bottom nav, nav menu, sidebar and open sidebar group border and the lines between their links | `--base-bg-low`, then `--color-white`; `--base-border-tertiary`, then `--color-gray-200` |
| `--ks-color-nav-text`, `--ks-color-nav-text-hover` | Bottom nav item and sidebar group label, and nav links on hover | `--base-text-tertiary`, then `--color-gray-500`; `--base-text-secondary`, then `--color-gray-700` |
| `--ks-color-nav-link`, `--ks-color-nav-active`, `--ks-color-nav-indicator` | Nav link and sidebar tab text, the current page's link or tab, and the underline under the current link on wide screens and the bar beside the current sidebar tab | `--base-text`, `--text-primary` and `--border-primary`, then `--color-gray-900`, `--color-accent-600` and `--color-accent-600` |
| `--ks-color-nav-menu-mobile`, `--ks-color-nav-hover` | Nav menu background on small screens, a menu link on hover, and the current sidebar tab | `--base-bg-base`, then `--color-white`; `--base-bg-hover`, then `--color-gray-50` |
| `--ks-shadow-menu` | Desktop nav menu shadow | `--shadow-md` |
| `--ks-bottom-nav-height` | How far a bottom action bar sits above the bottom of the screen on a page with the bottom nav | Fourteen spacing units, plus the border width and the safe area |
| `--ks-font-weight-normal` | Mobile header subtitle weight | `--font-weight-normal` |
| `--ks-color-hover-soft` | Settings link on hover | `--color-gray-50` |
| `--ks-color-on-hover` | Settings link and tab text on hover | `--ks-color-text` |
| `--ks-color-on-hover-muted` | Menu option, menu move button and copy button text on hover | `--ks-color-text-label` |
| `--ks-color-focus` | Input and checkbox focus border and ring | `--color-accent-500`, and `--color-accent-400` on a dark page |
| `--ks-color-link-strong-hover` | Section action and card link on hover | `--color-accent-900`, and `--color-accent-300` on a dark page |
| `--ks-color-badge-neutral` | Neutral badge background | `--color-gray-100`, and `--color-zinc-700` on a dark page |
| `--ks-color-fill-teal`, `-orange`, `-blue`, `-amber` | The four fill tones, for a stacked bar's segments and swatches and a toned progress bar | `#00b894`, `#f47230`, `#257de0` and `#f2a600`, and `#00a888`, `#e76624`, `#338ced` and `#d28e05` on a dark page |
| `--ks-color-on-fill-amber` | Text on the amber fill, where the other fills' text reads `--ks-color-on-fill` | `#0b0b0b`, and `#ffffff` on a dark page |
| `--ks-color-pass`, `--ks-color-fail` | A status line's pass and fail icon | `#0aac23`, `#dc3c3d` |
| `--ks-color-shaded` | Shaded panel background and border | `--color-surface-100`, and `--color-surface-800` on a dark page |
| `--ks-color-page`, `--ks-color-on-page` | The `html` element background and text | `transparent` and `CanvasText`, the browser defaults, so a page keeps the colours it has, and the `html` element tells the browser the page's mode so those defaults turn dark on a dark page |
Each colour variable in the table whose component changes on a dark page has a
`-dark` partner, such as `--ks-color-surface-dark`, that it reads there.

The navigation colours read the `--base-*` variables keystone_ui's nav used
before, when a host sets them, so a host that coloured its nav that way keeps
its colours.

Many roles default to a base role, so setting the base role recolours all of
them, and setting one of them on its own still overrides it:

| Base role | Roles that follow it |
|---|---|
| `--ks-color-text` | `text-display`, `text-heading`, `text-option`, `text-choice`, `nav-link`, `on-hover`, `on-neutral` |
| `--ks-color-text-muted` | `text-display-muted`, `text-choice-muted`, `text-option-muted`, `nav-text` |
| `--ks-color-text-secondary` | `text-body`, `on-overlay-muted` |
| `--ks-color-text-label` | `text-meter-label`, `nav-text-hover`, `on-hover-muted` |
| `--ks-color-icon` | `close`, `icon-soft` |
| `--ks-color-border` | `border-subtle`, `track`, `divider`, `nav-border` |
| `--ks-color-border-strong` | `border-control`, `border-choice` |
| `--ks-color-surface` | `table-body`, `nav`, `nav-menu-mobile`, `neutral` |
| `--ks-color-overlay` | `raised` |
| `--ks-color-hover` | `fill-muted`, `hover-raised`, `hover-soft`, `table-head`, `nav-hover`, `neutral-hover` |
| `--ks-color-link` | `nav-active`, `nav-indicator` |
| `--ks-color-on-fill` | `on-accent`, `on-danger` |
| `--ks-color-border-control` | `neutral-border` |

The base roles draw from the surface scale, which keystone_ui-colors sets per
account. The nav roles read the old `--base-*` variables first when a host sets
them.

Alerts and badges read a shade scale per status instead:
`--ks-color-success-*`, `--ks-color-warning-*`, `--ks-color-danger-*` and
`--ks-color-info-*`, each with shades 50, 100, 300, 400, 600, 700, 800 and 900, and 500 for danger. They
default to Tailwind's green, yellow and red, and to the accent scale for info.
An alert uses shades 50 and 800, and 900 and 300 on a dark page. A badge uses
100 and 700, and 900 and 400 on a dark page. A warning card's border uses
warning 400, and 700 on a dark page.

`--ks-color-violet-100`, `-400`, `-600`, `-700` and `-900` default to Tailwind's
violet, a colour no status uses. `ks-panel-dashed` beside `ks-panel` draws the
panel's border dashed in violet 600, and 400 on a dark page, and changes nothing
else about the panel. `ks-badge-violet` beside `ks-badge` draws a badge in the
same shades as the status badges.

```css
:root {
  --ks-radius-control: 9999px;
  --ks-font-weight-strong: 500;
  --ks-color-accent: #6200ee;
  --ks-color-accent-dark: #bb86fc;
}
```

## Classes

| Class | Use |
|---|---|
| `ks-button` | Every button |
| `ks-button-primary`, `ks-button-secondary`, `ks-button-danger` | Button color |
| `ks-button-sm`, `ks-button-md`, `ks-button-lg` | Button size |
| `ks-panel` | Panel border and background |
| `ks-panel-radius-md`, `ks-panel-radius-lg`, `ks-panel-radius-xl` | Panel corner radius |
| `ks-panel-padding-sm`, `ks-panel-padding-md`, `ks-panel-padding-lg` | Panel padding |
| `ks-panel-shadow` | Panel shadow |
| `ks-panel-shaded` | On a `ks-panel`, fills it with the shaded colour and draws its border in the same colour, for a result box |
| `ks-panel-selected` | On a `ks-panel`, outlines it in the selected border colour, for the option in use, including a shaded one |
| `ks-panel-action` | The row holding a panel's top-right text button, reaching 1.5 spacing units into the panel's top and right padding, with its `ks-text-button` padded by 1.5 spacing units on each side and 1 above and below and drawn with no underline |
| `ks-panel-header-sm` | On a panel's title row, draws its `ks-card-title` at 15px and its `ks-heading-note` at 15px in the text colour and the strong weight, for a small title with a bold amount beside it |
| `ks-input` | Text inputs, text areas and selects, with 10 spacing units on a single select's right so its text stops before its dropdown arrow |
| `ks-input-disabled` | A disabled input |
| `ks-input-group`, `ks-input-grouped`, `ks-input-addon` | A field with short text such as `$` or `hours` inside its border: the group draws the input's border, background and focus ring, the input inside it draws neither border nor focus ring, and the addon is that short text in small muted type |
| `ks-label` | Field label |
| `ks-required` | Required field marker |
| `ks-hint` | Field hint |
| `ks-error` | Field error |
| `ks-checkbox` | Checkbox |
| `ks-page` | Page padding |
| `ks-page-sm`, `ks-page-md`, `ks-page-lg`, `ks-page-xl` | Page maximum width, centered |
| `ks-page-offset-sm`, `ks-page-offset-md`, `ks-page-offset-lg`, `ks-page-offset-xl` | Space above a page |
| `ks-page-header`, `ks-page-header-title`, `ks-page-header-subtitle`, `ks-page-header-actions` | Page header and its parts |
| `ks-section-sm`, `ks-section-md`, `ks-section-lg` | Space above a section |
| `ks-section-header`, `ks-section-title`, `ks-section-subtitle`, `ks-section-action` | Section header and its parts |
| `ks-heading` | Every heading |
| `ks-heading-sm`, `ks-heading-md`, `ks-heading-lg` | Heading size |
| `ks-heading-row`, `ks-heading-note` | A heading with a short note at the right end of its row |
| `ks-caption` | Small uppercase text placed above a title or figure |
| `ks-caption-link` | Beside `ks-caption`, a caption in the link colour with space under it, such as the label above a quiz question |
| `ks-caption-normal-case` | Beside `ks-caption`, a small muted line in the case it was written, with letters spaced normally, in the normal weight, and its links in the link colour |
| `ks-caption-result` | Beside `ks-caption` and `ks-caption-normal-case`, a result line at 13px in the secondary text colour, with each `b` in it in the text colour and the strong weight |
| `ks-label-caps` | The look of `ks-caption` put on another component's label, such as a stat card label, a table column heading, a value list label or a link list row's type, and it overrides that label's own size, weight and colour |
| `ks-link` | A text link in the link colour |
| `ks-text-button` | A button drawn as small, underlined, muted text |
| `ks-fact`, `ks-facts` | A fact drawn as a small bordered box, and the row of facts holding it |
| `ks-paragraph` | Running text |
| `ks-value-list-row` | One row of a label and its value, with a line between rows |
| `ks-value-list-row-current` | On a `ks-value-list-row`, marks the current row of a link list with the accent tint across the row and an accent bar on its left edge, and reaches `--ks-value-list-reach` past the other rows on each side with the same padding back so its text stays in line with theirs, while the line above it stays as wide as the other rows' lines |
| `ks-value-list-label`, `ks-value-list-note`, `ks-value-list-value` | A row's label, the short note under it, and its value |
| `ks-value-list-end` | On the list, pushes each value to the right end of its row |
| `ks-value-list-total` | A row drawn with more weight, for a total |
| `ks-value-list-key` | On a `ks-value-list-row`, draws its value in large text without making the row a total |
| `ks-value-list-compact` | On the list, a compact result list: each label takes its natural width and wraps only when the row is too narrow, each value is drawn in the strong weight on one line at the right end of its row and never narrowed, rows are three quarters of a spacing unit apart above and below with 3 spacing units between label and value, and no line is drawn between rows |
| `ks-bar-chart-bar`, `ks-bar-chart-bar-shaded` | A bar chart's bars, filled in the first chart colour, and a bar drawn faded |
| `ks-bar-chart-bar-group-1` to `ks-bar-chart-bar-group-5` | On a `ks-bar-chart-bar`, fills the bar in its group's colour, from grey for the oldest group to the first chart colour for the newest |
| `ks-bar-chart-grid` | A bar chart's grid lines |
| `ks-bar-chart-text`, `ks-bar-chart-value` | A bar chart's axis and bar labels, and the value shown on a bar |
| `ks-metric-plain` | A stat drawn as a plain figure, padded with no card border or background |
| `ks-stat-card-note`, `ks-stat-card-fallback` | A stat's note under its value, and the muted fallback shown when its value is missing |
| `ks-card`, `ks-card-edge` | Card, and a card that runs edge to edge on small screens |
| `ks-card-body`, `ks-card-title`, `ks-card-summary`, `ks-card-cta`, `ks-card-link` | Card parts |
| `ks-card-warning` | On a `ks-card` or `ks-card-edge`, draws the whole border in the warning colour |
| `ks-card-meta` | A card's meta line, with a line in the border colour above it and two spacing units between that line and the text |
| `ks-alert` | Every alert |
| `ks-alert-info`, `ks-alert-success`, `ks-alert-warning`, `ks-alert-error` | Alert color |
| `ks-alert-body`, `ks-alert-content`, `ks-alert-title`, `ks-alert-message`, `ks-alert-message-titled`, `ks-alert-dismiss` | Alert parts |
| `ks-badge` | Every badge |
| `ks-badge-neutral`, `ks-badge-success`, `ks-badge-danger`, `ks-badge-warning`, `ks-badge-info` | Badge color |
| `ks-chip-row` | A row of chips laid side by side with 2 spacing units between them |
| `ks-chip` | A summary chip: centred extra small text in a box rounded at the control radius, taking an equal share of its row and breaking a long word rather than running past the screen |
| `ks-chip-neutral`, `ks-chip-success`, `ks-chip-danger`, `ks-chip-warning`, `ks-chip-info` | Chip tone, drawn in the tinted background and text colours of the badge of that tone |
| `ks-status-dot` | A small round mark showing an item's state |
| `ks-status-dot-neutral`, `ks-status-dot-success`, `ks-status-dot-danger`, `ks-status-dot-warning`, `ks-status-dot-info` | Status dot colour, the same as the text of the badge of that state |
| `ks-status-line`, `ks-status-icon`, `ks-status-icon-pass`, `ks-status-icon-fail` | A line of 13px text after a round icon, the icon with its check or cross in the on-fill colour, and the icon filled in the pass or fail colour |
| `ks-modal-backdrop`, `ks-modal-panel`, `ks-modal-header`, `ks-modal-title`, `ks-modal-close` | Dialog and its parts |
| `ks-action-menu`, `ks-action-menu-button` | Mobile action menu and the button that opens it |
| `ks-menu`, `ks-menu-trigger`, `ks-menu-option`, `ks-menu-checkbox`, `ks-menu-option-hidden`, `ks-menu-move` | Column picker and multi select menu and their parts |
| `ks-copy-button` | Copy button |
| `ks-theme-toggle-option` | Theme toggle button, filled when pressed |
| `ks-checkbox-row`, `ks-checkbox-row-input`, `ks-checkbox-row-label`, `ks-checkbox-row-hint` | Checkbox row and its parts |
| `ks-radio-card`, `ks-radio-card-highlight`, `ks-radio-card-label`, `ks-radio-card-hint` | Radio card and its parts |
| `ks-radio-card-value`, `ks-radio-card-block` | An answer's value shown on a radio card, and a full-width radio card that holds one beside its label |
| `ks-option-card`, `ks-option-card-selected` | Option card, and a chosen one |
| `ks-file-upload`, `ks-file-upload-drop-zone`, `ks-file-upload-drop-zone-active`, `ks-file-upload-inner`, `ks-file-upload-icon`, `ks-file-upload-prompt`, `ks-file-upload-browse`, `ks-file-upload-hint`, `ks-file-upload-file-name` | File upload and its parts |
| `ks-color-swatch`, `ks-color-picker-panel` | Colour picker swatch and its panel |
| `ks-metric-card` | Stat card and chart card |
| `ks-metric-card-compact` | Beside `ks-metric-card`, a compact stat card padded by 2 spacing units with corners at the surface radius |
| `ks-stat-card-value-compact` | Beside `ks-stat-card-value`, a compact stat card's value row, straight under its label, leaving 1.5 spacing units before the change or note beside the value, which sit level with it |
| `ks-stat-card-value-sm` | Beside `ks-stat-card-value`, a stat card's value drawn at 22px in the heading weight |
| `ks-stat-card-header`, `ks-stat-card-label`, `ks-stat-card-value`, `ks-stat-card-suffix`, `ks-stat-card-disclosure`, `ks-stat-card-emphasis`, `ks-stat-card-change`, `ks-stat-card-info` | Stat card parts |
| `ks-tone-neutral`, `ks-tone-muted`, `ks-tone-success`, `ks-tone-danger`, `ks-tone-warning`, `ks-tone-info` | Stat card value and change colour |
| `ks-chart-card-title` | Chart card title |
| `ks-link-card`, `ks-link-card-shadow`, `ks-link-card-padding-sm`, `ks-link-card-padding-md`, `ks-link-card-padding-lg` | Card link, its shadow and its padding |
| `ks-cta-banner`, `ks-cta-banner-title`, `ks-cta-banner-subtitle`, `ks-cta-banner-actions` | Call to action banner and its parts |
| `ks-feature-grid`, `ks-feature-grid-title`, `ks-feature-grid-subtitle`, `ks-feature-card`, `ks-feature-card-icon`, `ks-feature-card-title`, `ks-feature-card-description` | Feature grid and its cards |
| `ks-hero`, `ks-hero-inner`, `ks-hero-content`, `ks-hero-split`, `ks-hero-title`, `ks-hero-subtitle`, `ks-hero-badge`, `ks-hero-actions` | Hero and its parts |
| `ks-table`, `ks-table-head`, `ks-table-body`, `ks-table-header`, `ks-table-header-first`, `ks-table-header-middle`, `ks-table-header-last`, `ks-table-cell-first`, `ks-table-cell-middle`, `ks-table-cell-last`, `ks-table-compact`, `ks-table-phone-list-cell`, `ks-table-header-locked`, `ks-table-cell-locked`, `ks-table-toolbar`, `ks-table-sort-link`, `ks-table-sort-icon`, `ks-table-sort-icon-active` | Data table and its parts |
| `ks-code`, `ks-code-caption`, `ks-code-block` | Code block and its caption |
| `ks-diff-removed`, `ks-diff-added` | A line removed from a diff, in danger 800 text on a light danger background, and a line added, in success 800 text on a light success background, each keeping the code block's light text on a dark page |
| `ks-accordion`, `ks-accordion-item`, `ks-accordion-button`, `ks-accordion-answer` | Accordion and its parts |
| `ks-disclosure`, `ks-disclosure-summary`, `ks-disclosure-body`, `ks-disclosure-icon` | Disclosure and its parts |
| `ks-tab-bar`, `ks-tab`, `ks-tab-active` | Tab switcher, a tab, and the active tab |
| `ks-tab-bar-pills` | On a `ks-tab-bar`, draws each tab as a small outlined pill with 12px text, outlines the active tab in the accent colour, and leaves 10px under the row. Its tabs take their text size from it, so they carry no text size class of their own |
| `ks-tab-bar-underline` | On a `ks-tab-bar`, draws the tabs as plain 13px text over a line in the border colour under the whole row, underlines the active tab in the accent colour, and leaves 16px under the row. Its tabs take their text size from it, so they carry no text size class of their own |
| `ks-tab-bar-text-underline` | Beside `ks-tab-bar-underline`, draws the tabs in 14px text with no text underline under any label, and the active tab's label and underline in the text colour, in the heading weight |
| `ks-tab-count` | A tab's count, as plain muted text after its label |
| `ks-progress-track`, `ks-progress-bar`, `ks-meter-label` | Progress bar and its label |
| `ks-fill-teal`, `ks-fill-orange`, `ks-fill-blue`, `ks-fill-amber` | Fill tones, each filling the background in its colour and drawing text in the colour that sits on it, in light and dark mode, and coming after `ks-progress-bar` so a progress bar given a tone takes the tone's colour |
| `ks-stacked-bar`, `ks-stacked-bar-segment`, `ks-stacked-bar-amount`, `ks-stacked-bar-tip`, `ks-stacked-bar-tip-name`, `ks-stacked-bar-tip-value`, `ks-stacked-bar-legend`, `ks-stacked-bar-legend-item`, `ks-stacked-bar-swatch`, `ks-stacked-bar-legend-value` | Stacked bar and its parts: segments half a spacing unit apart with a focus ring for the keyboard, the amount inside a segment, the tooltip drawn as an overlay with a muted name and a strong amount, and the legend under the bar with its swatches and amounts |
| `ks-stacked-bar-legend-above` | Beside `ks-stacked-bar-legend`, a legend drawn above the bar, with no space above it and 2 spacing units between it and the bar |
| `ks-timeline-track`, `ks-timeline-bar`, `ks-timeline-queued`, `ks-timeline-waiting`, `ks-timeline-failed` | Timeline track, a try's bar, the time a try spent queued in a neutral grey, a step's waiting bar in the warning colour, and a failed try in the danger colour |
| `ks-funnel`, `ks-funnel-layer`, `ks-funnel-row`, `ks-funnel-label`, `ks-funnel-value`, `ks-funnel-bar`, `ks-funnel-transition`, `ks-funnel-bar-accent`, `ks-funnel-bar-sky`, `ks-funnel-bar-violet`, `ks-funnel-bar-amber`, `ks-funnel-bar-rose`, `ks-funnel-joined`, `ks-funnel-band`, `ks-funnel-band-label` | Funnel and its parts |
| `ks-bucket`, `ks-bucket-series`, `ks-bucket-label`, `ks-bucket-goal`, `ks-bucket-percent`, `ks-bucket-tank`, `ks-bucket-actual`, `ks-bucket-fill`, `ks-bucket-fill-over`, `ks-bucket-fill-over-warning` | Bucket and its parts |
| `ks-pipeline`, `ks-pipeline-header`, `ks-pipeline-title`, `ks-pipeline-subtitle`, `ks-pipeline-track`, `ks-pipeline-box`, `ks-pipeline-box-label`, `ks-pipeline-count`, `ks-pipeline-link-healthy`, `ks-pipeline-link-broken`, `ks-pipeline-count-amber`, `ks-pipeline-count-emerald`, `ks-pipeline-count-danger`, `ks-pipeline-count-muted` | Pipeline and its parts |
| `ks-empty-state` | Empty state, shown where a list or section has nothing in it |
| `ks-swipe-card`, `ks-swipe-empty`, `ks-swipe-empty-title`, `ks-swipe-empty-message`, `ks-swipe-actions`, `ks-swipe-button`, `ks-swipe-button-reject`, `ks-swipe-button-accept` | Swipe deck and its parts |
| `ks-bottom-nav`, `ks-bottom-nav-item`, `ks-bottom-nav-label` | Bottom nav bar, fixed to the bottom of small screens, and its items |
| `ks-bottom-action` | A page's main action, fixed to the bottom of small screens above the safe area, or directly above the bottom nav on a page that has one |
| `ks-nav-dropdown`, `ks-nav-dropdown-trigger`, `ks-nav-dropdown-caret`, `ks-nav-dropdown-menu` | Nav dropdown and its parts, including the links inside the menu |
| `ks-nav-item` | A nav link |
| `ks-navbar-title` | Navbar title on small screens |
| `ks-sidebar`, `ks-sidebar-logo`, `ks-sidebar-group-label`, `ks-sidebar-group-tabs`, `ks-sidebar-tab` | Vertical navigation panel, its logo, its group labels, the bordered container around an open group's tabs, and its tabs, with `active` marking the current tab |
| `ks-mobile-header-title`, `ks-mobile-header-back`, `ks-mobile-header-subtitle` | Mobile header parts |
| `ks-page-back`, `ks-breadcrumbs` | Space under a page's desktop Back link and breadcrumbs, with the Back link kept close above the breadcrumbs |
| `ks-settings-link`, `ks-settings-link-label` | Settings link and its label |
| `ks-grid-gap-sm`, `ks-grid-gap-md`, `ks-grid-gap-lg`, `ks-grid-gap-xl`, and the same with `-x-` and `-y-` | Grid gaps, both ways, across or down |
| `ks-form`, `ks-form-field`, `ks-form-field-checkbox` | Space between a form's fields, inside a field, and beside a checkbox |
| `ks-form-compact` | On a form, draws its field labels in extra small text and its inputs, selects and input groups with corners at seven eighths of the control radius, with 1.75 spacing units above and below an input's text and 2 on each side, keeping 1 on each side of an input inside an input group |
| `ks-theme-toggle` | Space between the theme toggle's buttons |
| `ks-color-picker-label` | Space under the colour picker's label |
| `ks-settings-link-chevron` | Settings link arrow colour |
| `ks-page-title` | Form page and show page title |

On small screens the page's `main` element is padded to clear the bottom nav,
and a page inside Hotwire Native hides the bottom nav and drops that padding.

```html
<button class="ks-button ks-button-primary ks-button-md">Save</button>
```

## License

MIT
