# MAObjects roadmap

Tasks from the theme code and example-site review, ordered by priority. Checked
tasks have been implemented and verified. Site configuration and editorial tasks
are identified separately where a theme change alone cannot resolve the finding.

## Priority 1: Safe output, tracking behavior, and accessibility

### [x] Escape metadata output and validate link destinations

The URL/Link display filter inserts metadata directly into both an HTML
attribute and link text. The primary-image link also inserts an unescaped
metadata URL. Document titles need escaping for their output context; header
meta attributes already use Omeka's escaping through `option()`.

- Escape link attributes and text separately, and validate allowed URL schemes
  before creating links. Preserve intended internal and external destinations.
- Escape plain-text header metadata without changing intentionally rich content
  elsewhere in the theme.
- Verify URLs and titles containing quotes, ampersands, and angle brackets,
  rejected schemes, empty values, and ordinary existing links.

Relevant files: [custom.php](custom.php), [items/show.php](items/show.php),
[common/header.php](common/header.php). Expected effort: small–medium.

### [ ] Add carousel pause controls and complete reduced-motion support

The homepage carousel can autoplay without an explicit pause control. Existing
reduced-motion styling covers the header search, but not carousel autoplay or
the animated back-to-top action.

- Provide an accessible pause/resume control when autoplay is enabled.
- Respect the visitor's reduced-motion preference for carousel movement,
  scrolling, and remaining theme animations.
- Verify keyboard activation, focus visibility, autoplay enabled/disabled,
  reduced motion, and single-slide or empty carousels.
- Review exhibition carousels separately where Exhibit Builder or another
  plugin controls their behavior.

Relevant files: [index.php](index.php), [js/uma-app.js](js/uma-app.js),
[css/sass/_maobjects.scss](css/sass/_maobjects.scss),
[docs/options-homepage.md](docs/options-homepage.md). Expected effort: medium.

### [x] Align the consent banner with the active tracker

The theme's consent code expects `window.siteIds`, while the Matomo plugin
observed on the Karibische Literaturen site initializes tracking independently
of the theme's consent cookies. The banner's rejection action therefore does
not control that plugin's tracking.

- Establish one component as the owner of tracking initialization and consent.
- Make acceptance, rejection, and withdrawal affect the active integration;
  distinguish cookie preferences from tracking preferences in the wording.
- Avoid showing a tracking consent prompt when no relevant integration is active.
- Verify initial visits, returning visits, acceptance, rejection, and withdrawal,
  including the behavior after a reload and with the plugin disabled.

Relevant files: [js/tracking-consent.js](js/tracking-consent.js),
[common/footer.php](common/footer.php). Coordinate with the Matomo plugin.

Implemented: the Matomo plugin gates tracking and its no-JavaScript beacon via
`matomo_require_consent`. The dedicated consent script handles the choice and
withdrawal, using a simple preference cookie scoped to the site and tracker.
Deploy both updates together. See [tracking consent](docs/options-footer.md#tracking-consent).

### [x] Make consent and scroll controls keyboard accessible

The original consent and scroll-to-top controls were clickable `div` elements.
The viewport also set `maximum-scale=1.0`, which could restrict zoom in browsers
that honor it.

- Use labelled native buttons with visible focus indicators.
- Remove viewport limits that restrict user zoom.
- Verify Tab navigation, Enter/Space activation, accessible names, and layout
  usability at increased zoom on desktop and mobile.

Relevant files: [common/footer.php](common/footer.php),
[common/header.php](common/header.php), [js/uma-app.js](js/uma-app.js),
[css/sass/](css/sass/).

Implemented: the consent controls and back-to-top control are labelled native
buttons with explicit focus rings. The back-to-top button cannot receive focus
while hidden and returns focus to the skip link after activation. Zoom limits
are removed. See [keyboard navigation and zoom](docs/options-general.md#keyboard-navigation-and-zoom).


## Priority 2: Search, navigation, media, and theme settings

### [x] Fix the alternative quick-search action on nested pages

With `replace_quicksearch` enabled, the relative action `items/browse` resolves
against the current page. On an item detail page it points to
`items/show/items/browse` instead of the browse route.

- Generate the action with Omeka's URL helper.
- Verify searches from the homepage, browse pages, item detail pages, and
  exhibition pages, including installations served from a subdirectory.

Relevant file: [common/header.php](common/header.php).

Implemented: the alternative search form uses `url('items/browse')` to generate
an escaped action that includes the installation base path. The README and
header documentation now describe the actual item browse results destination.

### [x] Show the effective sort direction in browse dropdowns

The dropdown can show "Date Added / Ascending" while Omeka reports descending
order. The helper assumes ascending whenever `sort_dir` is absent, ignoring
the effective default.

- Derive the selected direction from Omeka's actual sorting state.
- Verify default sorting and explicit ascending/descending selections on item
  and collection browse pages, preserving active filters when sorting changes.

Relevant file: [functions.php](functions.php).

Implemented: the shared helper reads the effective sort field and direction
from Omeka's request, including controller/plugin defaults absent from the URL.
The selected field also follows this state when DOM parsing is unavailable.
Field and direction changes retain active browse filters. The same helper fix
may also benefit the derived MAObjects Nikephoros theme.

### [x] Honor the navigation child-page setting

The unchecked string value `"0"` passes the comparison `!== 0`, so child pages
still render. Parent links become `#` whenever children exist, even when those
children should not be displayed.

- Normalize the setting before deciding whether to render child navigation.
- Keep parent pages reachable when child navigation is disabled or unavailable.
- Verify enabled and disabled states, parents without visible children, and
  keyboard and touch navigation.

Relevant files: [common/accessible-megamenu.php](common/accessible-megamenu.php),
[sub-navigation.php](sub-navigation.php), [config.ini](config.ini),
[css/sass/_maobjects.scss](css/sass/_maobjects.scss).

Implemented: both navigation templates normalize the checkbox value. Top-level
pages link directly to their destinations when child menus are disabled or no
visible, permitted child links exist. Nested parents remain listed even when
their descendants are unavailable, and empty submenus are omitted. Parent links
inside enabled dropdowns are visible. The collapsed search form and its empty
container no longer intercept submenu taps. Documentation and compiled CSS are
updated. These template and style fixes may also benefit MAObjects Nikephoros.

### [x] Restore or retire the header-image options

Configuration exposes a header image, alternative text, height, and position,
but the theme templates do not render the corresponding `#header-image`
element. CSS rules alone cannot make these options work.

- Restore rendering with the configured alternative text and display settings,
  or explicitly deprecate the options with guidance for existing installations.
- Verify desktop/mobile sizing, homepage visibility, and the empty-image case.
- Update the header documentation to describe the supported behavior.

Relevant files: [config.ini](config.ini), [common/header.php](common/header.php),
[common/theme_option_styles.php](common/theme_option_styles.php),
[css/sass/_maobjects.scss](css/sass/_maobjects.scss),
[docs/options-header.md](docs/options-header.md).

Implemented: the uploaded banner renders between the header and content with
escaped source and alternative text. Desktop and mobile settings cap the image
height; taller images are cropped at the selected top, center, or bottom without
distortion, while shorter images keep their proportional height. Blank mobile
limits inherit the desktop limit. Homepage visibility uses Omeka's routing and
homepage flag, including custom homepages; empty uploads produce no banner or
spacing. Existing option names and checkbox defaults are preserved. Descriptions,
documentation, and compiled CSS are updated. The shared template and style changes
may also benefit MAObjects Nikephoros.

### [x] Keep item and collection title visibility independent

The item setting emits the global selector `#dublin-core-title`, which also
hides collection metadata titles despite the separate collection setting.

- Scope the item rule to item pages.
- Verify all combinations of item and collection title visibility settings.

Relevant files: [common/theme_option_styles.php](common/theme_option_styles.php),
[collections/show.php](collections/show.php). Expected effort: small.

Implemented: the item rule targets `.items.show #dublin-core-title`, and the
collection rule targets `.collections.show #dublin-core-title`. All four setting
combinations were verified on rendered item and collection pages at desktop and
mobile widths, including preservation of page headings. Documentation is updated.
These scoped selectors may also benefit the derived MAObjects Nikephoros theme.

### [x] Preserve the complete file list when showing primary media

The primary-only lightGallery branch uses `array_splice()`, which removes the
first file from the array subsequently passed to `lightgallery_other_files()`.
That can omit an unsupported primary file from the download links.

- Select primary media without modifying the complete item file list.
- Keep the full list available for unsupported-file downloads.
- Verify single-file and mixed-file items, including an unsupported primary
  file, with primary-only display and other-file links enabled or disabled.

Relevant file: [items/show.php](items/show.php). Expected effort: small.

Implemented: primary-only gallery rendering uses `array_slice()` to select the
first file without changing the full list passed to unsupported-file downloads.
Documentation now explains that Other Files remains available when enabled.
PHP lint and 100 integration assertions passed across 40 rendered combinations,
including supported/unsupported primary files, single and mixed files, and all
gallery/primary-only/other-file setting combinations. Verification changed no
stored records or files. This fix may also benefit MAObjects Nikephoros.

### [x] Preserve item plugin hooks in list view

The item grid calls `public_items_browse_each`, while the item list does not.
Changing the layout can therefore remove plugin-provided content.

- Invoke the per-item hook in both layouts with the same view and item context.
- Verify hook output appears exactly once per item in grid and list views,
  including suitable placement at narrow widths.

Relevant file: [items/browse.php](items/browse.php). Expected effort: small.

Implemented: list view now calls `public_items_browse_each` below each item's
main content, with the same item and view context as grid view. Empty, single,
and multiple-item results were verified for call count, order, and context.
Browser checks confirmed output visibility and placement at desktop and mobile
widths. This template fix may also benefit MAObjects Nikephoros.

### [x] Explain empty item search and browse results

When no items match, the browse template renders an empty records area without
a clear message or recovery action.

- Display a translated no-results message and an appropriate way to revise the
  search or clear active filters.
- Distinguish an empty collection of public items from a search with no matches
  where that helps visitors choose their next action.
- Verify unfiltered browsing, text searches, combined filters, and optional
  Facets integration, including installations served from a subdirectory.

Relevant files: [items/browse.php](items/browse.php),
[docs/options-items_browse.md](docs/options-items_browse.md).
Expected effort: small.

Implemented: zero-result pages distinguish displayed search/filter criteria from
unfiltered empty browsing. Filtered results provide a clean browse-all link and
a revise-search link preserving query parameters through Omeka's helpers. New
messages and labels use translation calls. PHP lint, 74 integration assertions,
and 32 desktop/mobile browser scenarios passed, including combined and
plugin-provided filters, the Facets hook present/absent, subdirectory URLs,
populated grid/list views, and keyboard activation of recovery links. This
template improvement may also benefit MAObjects Nikephoros.

### [ ] Complete translation support for theme controls

The alternative search form and tag-filter status messages contain hardcoded
English. The new configuration form's expand/collapse labels also need review
as part of a consistent translation approach.

- Use Omeka's translation facilities for theme-owned labels, placeholders,
  accessible names, and dynamic status messages.
- Pass translated strings to JavaScript safely and handle counts with plural
  forms rather than assembling English sentences in the browser.
- Verify English and another configured locale, including empty tag results,
  singular/plural counts, and search controls.

Relevant files: [common/header.php](common/header.php),
[items/tags.php](items/tags.php), [js/maobjects.js](js/maobjects.js),
[config.ini](config.ini), [js/theme-configuration.js](js/theme-configuration.js).
Expected effort: small–medium.

### [x] Correct background and border color fallbacks

The background and border color defaults assign `$buttonBgColor` rather than
the variables actually emitted into the stylesheet. Empty options can therefore
produce empty CSS declarations instead of the intended defaults.

- Apply each fallback to the corresponding color variable.
- Verify empty settings, configured colors, and existing installations without
  saved values for those options.

Relevant file: [common/theme_option_styles.php](common/theme_option_styles.php).
Expected effort: small.

Implemented: each fallback now assigns its own emitted color variable. Empty or
missing backgrounds use `#FFFFFF`, and empty or missing borders use `#DEDEDE`.
Configured values remain intact. PHP lint and six rendered CSS cases passed,
covering missing, empty, independently configured, and black colors. Documentation
is updated. This fix may also benefit MAObjects Nikephoros.

### [x] Remove duplicate item navigation IDs

Item pages render previous/next navigation above and below the record, repeating
the `previous-item` and `next-item` IDs in one document.

- Use classes or unique IDs while retaining both navigation locations.
- Check styles and scripts for dependencies on the old selectors.
- Verify both navigation blocks, first/last item boundaries, and keyboard use.

Relevant files: [items/show.php](items/show.php),
[css/sass/_maobjects.scss](css/sass/_maobjects.scss). Expected effort: small.

Implemented: the lower controls now use `previous-item-bottom` and
`next-item-bottom`, retaining the upper IDs and existing navigation classes.
No theme or installed-plugin styles/scripts depended on the old IDs. Rendered
first, middle, and last public items have unique navigation IDs and matching
top/bottom destinations, with appropriate boundary links. PHP lint and 24
desktop/mobile browser assertions passed for visibility and keyboard activation.
This template fix may also benefit MAObjects Nikephoros.

## Priority 3: Exhibition usability and documentation

### [ ] Make exhibition entry points easier to find

On mobile, the Karibische Literaturen landing page devotes much of the first
screen to navigation, a long heading, and the cookie banner. The Catalan poetry
homepage would benefit from an earlier route into the poems.

- Review mobile header spacing and heading sizes without reducing readability.
- Add prominent entry links, such as "Ausstellung entdecken", where appropriate
  in the exhibition content, or "Gedichte entdecken" for a poetry exhibition.
- Check the result at narrow widths and with the consent banner visible.

Scope: shared styles in [css/sass/](css/sass/) and editorial changes to the
individual exhibitions; avoid hardcoding exhibition-specific text in the theme.

### [ ] Correct page language and image-link names

The reviewed live Karibische Literaturen and Catalan poetry pages declare
`en-US` despite predominantly German content. Some image links also have no
accessible name.

- Review the Omeka locale configuration and mark passages in other languages
  where appropriate.
- Give image-only links meaningful alternative text or another accessible name.
- Check generated gallery/shortcode markup as well as editorial content, and
  verify the resulting page language and link names with assistive technology.
- Review Exhibit Builder image-only links in particular: the reviewed poetry
  page contains linked images with empty alternative text. Decorative images
  may keep empty alternative text when their links have another meaningful name.

Scope: site configuration, exhibition content, and the theme or plugin that
generates each affected link. The theme obtains the page language through
`get_html_lang()` in [common/header.php](common/header.php).

### [ ] Improve exhibition image loading and reserve layout space

The reviewed exhibition pages contain multiple full-size images without explicit
dimensions or lazy loading. Transfer sizes and loading behavior have not yet
been measured, so establish a baseline before choosing optimizations.

- Measure image transfer sizes and layout movement on representative desktop
  and mobile exhibition pages.
- Reserve image space using intrinsic dimensions or suitable aspect ratios.
- Defer below-the-fold images while keeping the main visible image eager.
- Consider responsive image sizes where the available derivatives suit the
  layout; preserve access to full-size images and gallery behavior.
- Compare loading and layout before and after the change, including narrow
  widths and a slower connection.

Scope: exhibition content and the theme or plugin that generates the images,
including Exhibit Builder. Expected effort: assess after baseline measurements.

### [x] Repair the documentation index

[docs/README.md](docs/README.md) links to the nonexistent
`options-header_footer.md`, although header and footer documentation now live
in separate files.

- Replace the broken entry with links to [header](docs/options-header.md) and
  [footer](docs/options-footer.md) documentation.
- Check relative links throughout the documentation.

## Completion guidance

- Implement each fix as a focused change with the relevant verification above.
- Document new or changed user-facing behavior in [docs/](docs/) in the same
  change, and keep [README.md](README.md) and [CHANGELOG.md](CHANGELOG.md) current.
- Rebuild and include compiled CSS when changing Sass sources. Lint changed PHP
  files and check affected pages at desktop and mobile widths.
- Note shared fixes that may also benefit the derived
  [MAObjects Nikephoros theme](https://github.com/UB-Mannheim/theme-maobjects-nikephoros).
- Mark tasks complete only after implementation and verification. The review
  found no PHP syntax errors across the 20 theme PHP files; this does not verify
  runtime behavior or resolve the tasks above.
