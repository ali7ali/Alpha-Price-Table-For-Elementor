=== Alpha Price Table For Elementor ===
Author: ali7ali
Contributors: ali7ali
Tags: price-table, price, elementor, comparison, table
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.3.2
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Alpha Price Table For Elementor is a powerful plugin offering premium and customizable price table features for WordPress.

== Description ==
Alpha Price Table For Elementor allows you to create highly customizable and responsive price tables with advanced features. With an intuitive live editing experience and seamless Elementor integration, it's the perfect solution for building beautiful pricing tables for any website.

= Features =
* Fully customizable price tables
* Support for custom icons before or after text
* Responsive design with live editing
* Seamless integration with Elementor Website Builder

= Why Choose Alpha Price Table? =
With Elementor's exclusive toolset and our advanced pricing table widget, you can create stunning, mobile-friendly price tables effortlessly. Control font sizes, padding, margins, and even column ordering for a perfect responsive design.

= Demo =
Check out the widget demo [here](https://ali-ali.org/project/alpha-price-table-for-elementor/).

= Contributions and Bug Reporting =
We welcome contributions to this plugin. Report bugs or submit code on GitHub: [Alpha Price Table GitHub Repository](https://github.com/ali7ali/Alpha-Price-Table-For-Elementor).

= Support =
For community support, visit the WordPress.org forums. For efficient issue resolution, report bugs on GitHub: [Report an Issue](https://github.com/ali7ali/Alpha-Price-Table-For-Elementor/issues/new/choose).

== Installation == 

= Minimum Requirements =
* WordPress 6.4 or greater
* PHP version 7.4 or greater
* MySQL version 5.0 or greater

= Recommended Server Configuration =
* PHP version 8.1 or greater
* MySQL version 5.6 or greater
* WordPress memory limit of 128 MB or higher

= Installation Steps =
1. Ensure you have the [Elementor Website Builder](https://wordpress.org/plugins/elementor/) plugin installed and activated.
2. Navigate to the WordPress Dashboard and click "Plugins" > "Add New."
3. Search for "Alpha Price Table For Elementor."
4. Click "Install Now" and then "Activate."
5. Alternatively, upload the plugin manually via FTP to `/wp-content/plugins/` and activate it through the "Plugins" screen.

== Upgrade Notice ==

= 1.2.0 =
- Requires WordPress 6.4+ and PHP 7.4+; Elementor 3.22+ recommended. Styles now load only when the widget is present, and translations rely on WordPress.org auto-loading.

= 1.1 =
- Compatibility for WP 6.8

== Changelog ==

= 1.3.2 =
* Restore pricing table buttons and footers for existing tables with empty or placeholder links.

= 1.3.1 =
* Show the price table button only when it has a destination.
* Tested with WordPress 7.2.

= 1.3.0 - 2026-06-15 =
* Compatibility for WordPress 7.0.
* Compatibility for Elementor 4.x.
* Added _content_template() for Elementor editor live preview.
* Removed legacy back-compat function shims.
* Added .editorconfig and .gitignore.
* Removed the editor-only preview stylesheet so Elementor uses the real widget styles.
* Added PHPCS and POT generation GitHub Actions workflows.

= 1.2.0 =
* Tested with WordPress 6.9 and Elementor 3.22.
* Minimum requirements set to WP 6.4 and PHP 7.4.
* CSS now registers per widget (with cache-busting) instead of loading globally.
* Removed manual text domain loading (handled by WordPress.org) and tightened external link security.
* Added focus-visible and RTL support for improved accessibility.

= 1.1 =
* Compatibility for WP 6.8
