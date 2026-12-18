# Change log

## Unreleased

### Fixed
- Security: `composer/installers` updated to 2.4.0, fixing the path traversal advisory GHSA-cq4x-wmwc-7frq.
- Schema: rebuilt the Team `Person` schema piece as a self-contained class on the Tour Operator core 2.2 schema helpers. It no longer depends on the legacy `LSX_TO_Schema_Graph_Piece` base class, which core is removing; without this change, team pages emit no Person schema with the new core. ([TO-171](https://linear.app/lightspeedwp/issue/TO-171))
- Schema: the Team schema is only registered when the core 2.2 schema helpers are available, so older core versions get no Team schema rather than a fatal error, and a standalone JSON-LD block is printed when Yoast SEO is inactive.
- Schema: `sameAs` only lists full http(s) profile URLs, once each. Handles, the defunct Google+ field and Skype are excluded.
- Schema: `email` is only output when it is a valid address. `jobTitle` excludes "Uncategorized" and separates roles with ", ".
- Schema: associated tours and accommodation are output as `knowsAbout` nodes (`TouristTrip` and `LodgingBusiness`, with name and URL) instead of "Associated Tours" and "Associated Accommodation" `additionalProperty` values, which are not valid on a Person. Only published items are listed, once each. ([TO-171](https://linear.app/lightspeedwp/issue/TO-171))
- Schema: `makesOffer` is no longer output, as it is not part of the approved Schema 2.0 mapping.

### Changed
- CI: `10up/action-wordpress-plugin-deploy` upgraded to 2.3.0 and pinned to its commit SHA, and `shivammathur/setup-php` pinned to 2.41.0. Tag deploys use `actions/checkout@v7` with read-only token permissions, and the Sentry source map build runs on Node 26.

### Added
- PHPUnit regression tests for the Team schema (`composer test`). PHPUnit dev dependency updated to `^10.5`.
- Sentry release workflow (TO-271). Tour Operator reports this plugin's errors from developers' local sites with the release `to-team@<version>+<short commit>`. Each push now creates that release in the `tour-operator-server` and `tour-operator-frontend` projects, with linked commits for suspect commits and source maps for `build/`. `SENTRY_SOURCEMAPS=1 npm run build` writes hidden source maps without changing the built JavaScript. The workflow skips itself until the `TO_EXTENSIONS_ACTIONS` secret is set.

## [[2.2]](https://github.com/lightspeeddevelopment/to-team/releases/tag/2.2) - 2026-07-29

### Description
This release renames and rebuilds the team member block variations for consistency, and adds new "related" block variations for surfacing connected content on the team member edit screen.

### Added
- New block variations for surfacing content connected to a team member: `special-related-team`, `review-related-team`, and `post-related-team` (matching the existing `accommodation-related-team`, `destination-related-team`, and `tour-related-team` pattern)
- `Team - Social Links` block variation, with custom field integration and editor styling
- Hero section (featured-image cover with post/archive title and tagline) added to `templates/archive-team.html` and `templates/single-team.html`
- Archive description content section added above the team query loop in `templates/archive-team.html`

### Fixed
- Security: escaped `tel:` and `mailto:` contact links in `lsx_to_team_contact_number()` and `lsx_to_team_contact_email()` template tags using `esc_url()` and `esc_html()`.
- Security: escaped social profile URLs and icon class with `esc_url()` and `esc_attr()` in `lsx_to_team_social_profiles()`.
- Security: added `ABSPATH` early-exit guard to all class files, config includes, template tags, and the team-card pattern, including `class-to-team-schema.php`.
- Bug: fixed user array population in `config-team.php` — the `$users` array was being overwritten on each iteration instead of appended; `WP_User_Query` is now also scoped to the `team` edit screen to avoid unnecessary queries.
- Bug: `glob()` call in `LSX_TO_Team_Blocks::register_blocks()` no longer iterates when the directory is empty or does not exist; prevents PHP warnings on fresh installs.
- Bug: `parse_url()` replaced with `wp_parse_url()` in the contact-link URL normalisation method.
- Bug: `posts_per_page` for Envira Gallery queries changed from string `'-1'` to integer `-1`.
- Bug: taxonomy `rewrite` for the `role` taxonomy corrected from `array( 'role' )` to `array( 'slug' => 'role' )`.
- i18n: `load_plugin_textdomain()` simplified to use WordPress auto-discovery (second and third arguments removed).
- Code quality: inline `phpcs:ignore` comment updated to the modern `phpcs:ignore WordPress.CodeAnalysis.AssignmentInCondition.Found` format.
- Docs: added missing docblocks for `lsx_to_maps_args()` and `lsx_to_has_maps_location()` in `class-to-team-frontend.php`.
- Copy: shortened the team archive description text in `templates/archive-team.html`.

### Updated
- `Requires Plugins: tour-operator` added to plugin header.
- Version bumped to `2.2.0` in plugin header and `readme.txt`.
- `readme.txt`: tested up to WordPress 7.0; stable tag updated to `2.2.0`; corrected theme name from "to Theme" to "LSX Theme"; fixed two incomplete FAQ question headings.
- Breadcrumbs on `templates/archive-team.html` and `templates/single-team.html` rebuilt as a full-width, `primary`-coloured band using the `yoast-seo/breadcrumbs` block, replacing the shared `breadcrumbs` template part on the archive template and the previous `primary-900` styling on the single template.
- Sticky menu on `templates/single-team.html` restyled for improved accessibility and visual consistency (contrast background/text colours, active/hover states, medium font size).
- Section padding across `templates/single-team.html` (About, Accommodation, Tours, Destinations, Reviews, Specials) unified to `var:preset|spacing|50` for consistent vertical rhythm.

### Schema Fixes
- Schema: `@type` simplified from a single-item array to a plain `'Person'` string.
- Schema: `@id` updated from `#person` to `#/schema/person/{id}` to avoid collisions on multi-person pages.
- Schema: `name` now uses `get_the_title( $post->ID )` instead of `$post->post_title` directly.
- Schema: `description` now uses `\lsx\schema\Helpers::strip_to_text()` on `apply_filters( 'the_content', … )` instead of a bare `wp_strip_all_tags()` on raw post content.
- Schema: removed duplicate `memberOf` property (same reference as `worksFor`); `worksFor` is retained.
- Schema: replaced the semantically incorrect `owns` property with `additionalProperty` `PropertyValue` entries via a new `add_associated_property()` helper — connected tours listed as "Associated Tours", connected accommodation as "Associated Accommodation".
- Schema: `add_products()` renamed to `add_associated_products()` to reflect the corrected output type.

### Schema Added
- Schema: new `add_same_as()` method that reads `facebook`, `twitter`, `googleplus`, `linkedin`, and `pinterest` custom fields and outputs them as a `sameAs` array on the `Person` node.
- Schema: new `add_associated_property()` helper that builds a single `additionalProperty` `PropertyValue` from a list of related post IDs.

## [[2.1]](https://github.com/lightspeeddevelopment/to-team/releases/tag/2.1) - 2025-12-20

### Description
This release includes major plugin structure refactoring, field improvements, and proper block editor template support for the Team post type.

### Added
- Block editor templates for team archive and single pages (`templates/archive-team.html` and `templates/single-team.html`)
- New `LSX_TO_Team_Templates` class for proper template registration

### Updated
- Refactored all class files to use consistent `to-team` naming convention (removed `lsx-to-` prefix)
- Post, accommodation, destination and tour relation fields with improved CMB2 configurations
- Plugin assets converted to PNG format for better quality (banners and icons)
- Updated CMB2 field configurations for better customization options
- Improved field descriptions and user guidance

### Fixed
- Corrected template class naming from `LSX_TO_Specials_Templates` to `LSX_TO_Team_Templates`
- Registration of the default team single and archive templates
- Block editor template compatibility issues

### Changed
- Class file structure: `class-lsx-to-team-*.php` → `class-to-team-*.php` for consistency
- Removed incorrect `class-to-specials-templates.php` file

### Security
- Tested with WordPress 6.9+
- Tested with PHP 8.0+

## [[2.0.0]](https://github.com/lightspeeddevelopment/to-team/releases/tag/2.0.0) - 2025-05-09

### Description
The following PR contains the code for the block updates and the removal of the legacy code.

### Added
- WordPress block editor support
- Tour Operator 2.0 Support.

### Updated
- Custom fields to CMB2 and its add-ons.
- WPCS warnings notices fixed.

### Removed
- Old PHP Templates, function and legacy template code.

### Security
- Tested with WordPress 6.8.1

## [[1.2.7]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.7) - 2023-08-09

### Security
- General testing to ensure compatibility with latest WordPress version (6.3).

## [[1.2.6]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.6) - 2023-04-20

### Security
- General testing to ensure compatibility with latest WordPress version (6.2).

## [[1.2.5]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.5) - 2022-12-23

### Updated
- Updated the WP User Queries.
- The Post Connections text.

### Security
- General testing to ensure compatibility with latest WordPress version (6.1.1).

## [[1.2.4]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.4) - 2022-09-12

### Security
- General testing to ensure compatibility with latest WordPress version (6.0).

## [[1.2.3]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.3) - 2021-01-15

### Added
- Allowing the block editor for the single team description area.

### Updated
- Documentation and support links.

### Security
- General testing to ensure compatibility with latest WordPress version (5.6).

## [[1.2.2]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.2) - 2020-03-30

### Fixed
* Fix - Fixing the options for the Team widget, making sure all of them work, also on shortcode mode.

### Security
- General testing to ensure compatibility with latest WordPress version (5.4).
- General testing to ensure compatibility with latest LSX Theme version (2.7).


## [[1.2.1]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.2.1) - 2019-12-19

### Added
- Changing a variable name $ID to $id.
- Enabled the sorting of the gallery field.
- General testing to ensure compatibility with latest WordPress version (5.3).
- Checking compatibility with LSX 2.6 release.

### Fixed
- Changing the map priority on the single team pages.


## [[1.2.0]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.1.2) - 2019-09-27

### Added
- Adding the .gitattributes file to remove unnecessary files from the WordPress version.
- Adding the Posts slider to the single team.
- Adding the map option for single team.
- Adding width and height to the map.
- Adding map filters.
- Added in a 'Person' Schema via the Yoast WordPress SEO plugin.


## [[1.1.1]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.1.1) - 2019-08-06

### Fixed
- Removed API Call Error.


## [[1.1.0]](https://github.com/lightspeeddevelopment/to-team/releases/tag/1.1.0) - 2017-10-10

### Added
- Added compatibility with LSX 2.0.
- Added compatibility with Tour Operator 1.1.
- Support LSX Theme 2.0 new designs.
- New project structure.
- Updated the the way the post type registers to match the refactored TO plugin.
- Updated the registering of the metaboxes.

### Fixed
- Fixed scripts/styles loading order.
- Fixed small issues.
- Replaced 'global $tour_operators' by 'global $tour_operator'.


## [[1.0.4]]()

### Added
- Standardized the Gallery and Video fields.
- Added in an option to disable the team member panel if you just want an archive.


## [[1.0.3]]()

### Added
- Fixed menu navigation improved.

### Fixed
- Make the addon compatible with the latest version from TO Search addon.
- API key and email grabbed from the correct settings tab.
- Added TO Search as subtab on LSX TO settings page.
- Code refactored to follow the latest Tour Operator plugin workflow.
- Small fixes on front-end fields.
- Fixed content_part filter for plugin and add-ons.


## [[1.0.2]]()

### Fixed
- Fixed all prefixes replaces (to_ > lsx_to_, TO_ > LSX_TO_).


## [[1.0.1]]()

### Fixed
- Reduced the access to server (check API key status) using transients.
- Made the API URLs dev/live dynamic using a prefix "dev-" in the API KEY.


## [[1.0.0]]()

### Added
* First Version.
