=== Paid Memberships Pro - Mobile Reports Dashboard Add On ===
Contributors: strangerstudios
Tags: pmpro, reports, admin, mobile reports
Requires at least: 5.4
Tested up to: 7.2
Requires PHP: 7.3
Stable tag: 1.0.3

== Description ==
A streamlined membership site reports dashboard designed for mobile and responsive screens that loads outside of your WordPress admin.

Simply install and activate the plugin and the reports dashboard will be added to your site at the URL www.YOURDOMAIN.com/pmpro-reports-dashboard/. You must be logged in as the administrator or membership manager role to access reports.

== Installation ==

1. Upload the `pmpro-reports-dashboard` directory to the `/wp-content/plugins/` directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.
1. Navigate to www.YOURDOMAIN.com/pmpro-reports-dashboard/ to load the dashboard.
1. Optionally use your mobile device's "Add to Home Screen" feature to add the app to your device for instant access.

== Frequently Asked Questions ==

= I found a bug in the plugin. =

Please post it in the issues section of GitHub and we'll fix it as soon as we can. Thanks for helping. https://github.com/strangerstudios/pmpro-reports-dashboard/issues

== Changelog ==

= 1.0.3 - 2026-12-09 =
* ENHANCEMENT: Rewrite rules are now flushed only when the dashboard's rules are missing instead of on every page load. #20 (@dparker1005)
* BUG FIX: Report tables on the mobile reports dashboard now fit on phone-width screens. #19 (@dparker1005)
* BUG FIX: The mobile reports dashboard header link now reads "Back to admin", matching where it goes. #21 (@dparker1005)
* BUG FIX: Fixed the mobile reports dashboard on sites where WordPress is installed in its own directory. #22 (@dparker1005)

= 1.0.2 - 2026-10-01 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #18 (@dparker1005)
* ENHANCEMENT: The mobile reports dashboard now shows your last loaded reports right away while fresh data loads. #17 (@dparker1005)
* ENHANCEMENT: The mobile reports dashboard service worker no longer caches the dashboard page or report responses, so report data is always loaded from the site. #17 (@dparker1005)
* BUG FIX: Fixed the login check failing for logged-out visitors on the mobile reports dashboard, which prevented the login prompt from showing. #17 (@dparker1005)
* BUG FIX: Fixed the mobile reports dashboard not loading when a service worker could not be registered or is not supported, such as on sites served over HTTP. #17 (@dparker1005)
* BUG FIX: Fixed the mobile reports dashboard service worker deleting caches that belong to other plugins when it updates. #17 (@dparker1005)
* BUG FIX: Fixed the error message for an invalid report name not being shown. #18 (@dparker1005)

= 1.0.1 - 2026-05-04 =
* BUG FIX: Fixed duplicate "View Mobile Reports" button appearing on the PMPro Reports admin page in PMPro v3.0+ where two `h1` tags caused the button to be added twice. #14 (@kimcoleman)

= 1.0 - 2024-01-05 =
* FEATURE: The mobile reports dashboard is now a PWA (Progressive Web App) and can be added to your mobile device's home screen for instant access.
* FEATURE: Overhauled design with faster updates.

= 0.3.1 - 2021-12-03 =
* BUG FIX/ENHANCEMENT: Removed duplicate button to view detailed report in WordPress admin.
* BUG FIX/ENHANCEMENT: Improved CSS to fix the toggle buttons to show/hide per-price rows in reports.
* BUG FIX/ENHANCEMENT: Removed loading an unnecessary Google Font and replaced with a default web safe font.
* ENHANCEMENT: Updated tested up to value for WordPress to v5.8.2
* ENHANCEMENT: Wrapped all strings for translation and added GitHub action to generate translations.

= .3 =
* ENHANCEMENT: Added some wrapping html, including jquery, and opening up the new sales widget sub rows.

= .2 =
* ENHANCEMENT: Added links to plugin row meta to view reports and access plugin documentation.
* ENHANCEMENT: Added filter to customize the included reports, titles, and display order.
* BUG: Fixed display for new toggle rows for Membership Signups report

= .1.1 =
* Added readme.txt
* Added link to view full report in WordPress admin.

= .1 =
* Initial version of the plugin.
