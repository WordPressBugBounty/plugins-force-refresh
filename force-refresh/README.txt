=== Force Refresh ===
Stable tag: 4.0.0
Contributors: jordanleven
Tags: refresh, reload, live reload, page refresh, scheduled
Requires PHP: 7.4
Requires at least: 5.9
Tested up to: 7.2
License: GPLv2 or later
Force Refresh lets you request page refreshes for visitors viewing your site, whether you want to refresh the whole site or a single page.


== Description ==
Force Refresh gives you a fast, reliable way to request or schedule browser refreshes for visitors currently viewing your site. It's ideal for single-page applications, live feeds, and any experience where fresh content matters.

== Features ==
- Request a browser refresh with a single click, using the client-side refresh interval you've configured.
- Schedule any number of site refreshes in advance.
- Refresh individual pages or posts when you need a more targeted update.
- Choose refresh intervals from 30 seconds up to four hours.
- Extend refresh permissions to any role with the "Invoke Force Refresh" capability.
- Works with both parent and child themes.

== Feature Requests and Bug Reports ==
- Report bugs through the [Support tab](https://wordpress.org/support/plugin/force-refresh).
- Share feature requests on [GitHub](https://github.com/jordanleven/force-refresh/issues). Force Refresh is open source, and pull requests are welcome.

== Installation ==
Upload Force Refresh to your site and activate it. When you're ready to request a refresh, go to "Tools", select "Force Refresh", and click "Force Refresh Site".

== Screenshots ==
1. Under Tools, open Force Refresh to refresh your site right away and see what's scheduled.
2. Use "Schedule" to pick a date and time for a refresh: no need to be at your desk when it goes out.
3. Add Force Refresh to the WordPress admin bar to refresh your site from anywhere in the dashboard.
4. On the Settings tab, choose how often visitors' browsers check for a refresh. Pick a popular interval or set a custom one.
5. To refresh a single page or post, find the "Force Refresh" section in its editor.
6. Want to see what changed? Open "Release Notes" from the Settings tab to browse every version of Force Refresh.
7. If you're having trouble, open "Troubleshooting" from the Settings tab to check your site's details and turn on Debug Mode, which logs extra information to the browser console.

== Changelog ==
#### 4.0.0
_Released on December 26, 2026_

##### **New Features**
* The Force Refresh admin page has been redesigned. Refresh and Settings now have their own tabs, scheduling uses a new date and time picker, and release notes are easier to browse. <!-- icon: palette -->
* What's New is now available any time from Settings. Open it to revisit the highlights of your current version. <!-- icon: gift -->

##### **Changes**
* Add support for WordPress 7.2.

##### **Fixes**
* Fix an issue where a page stopped checking for refreshes until it was reloaded if the server answered a check with a JSON error, such as 429 (too many requests) or 503 (service unavailable). A page that missed a check while its tab was asleep, offline or in the back/forward cache now also checks as soon as it resumes, without checking more often than the refresh interval.
* Fix an issue where code snippets on other WordPress admin pages could lose their spacing.
* Fix an issue where a site behind a CDN could not switch its update method away from Static file.
* Fix an issue where posts and pages on sites with plain permalinks did not check for refreshes when the update method was WordPress API.
* Fix an issue where keyboard focus was lost after deleting a scheduled refresh.
* Fix an issue where a refresh the site rejected was reported as sent.
* Fix an issue where the settings saved message came back each time the page was reloaded.
* Fix an issue where screen readers did not say which version a release notes section was for.
* Fix an issue where the last refresh time disappeared when the page was reloaded. It now also covers scheduled refreshes and refreshes by other admins.
* Fix an issue where Troubleshooting was blank when WordPress.org could not be reached.
* Fix an issue where the Force Refresh page could take several seconds to open when WordPress.org was slow or could not be reached.

#### 3.2.3
_Released on December 13, 2026_

##### **Fixes**
* Fix an issue where reopening the Submit Debug Report window right after closing it could lead to unexpected behavior.

##### **Changes**
* Performance enhancements and bug fixes.

#### 3.2.2
_Released on November 17, 2026_

##### **Changes**
* Performance enhancements and bug fixes.

#### 3.2.1
_Released on September 13, 2026_

##### **Changes**
* Performance enhancements and bug fixes.

#### 3.2.0
_Released on August 13, 2026_

##### **Changes**
* Add support for WordPress 7.1.
* Performance enhancements and bug fixes.

#### 3.1.2
_Released on August 1, 2026_

##### **Changes**
* Performance enhancements and bug fixes.

#### 3.1.1
_Released on June 13, 2026_

##### **Changes**
* Performance enhancements and bug fixes.

#### 3.1.0
_Released on May 16, 2026_

##### **New Features**
* Static file polling is now available as an opt-in setting. Enable it to reduce server load on high-traffic sites by serving version checks from a static file instead of a live API request.

##### **Changes**
* Add support for WordPress 7.0.

#### 3.0.0
_Released on April 22, 2026_

##### **New Features**
* Introducing scheduled refreshes. Plan site-wide refreshes in advance so they happen exactly when you need them.
* Force Refresh now supports a wider range of older WordPress and PHP versions, including WordPress 5.9 and PHP 7.4.
* Redesigned the troubleshooting section with a clearer layout for debug controls, site details, health checks, and added an easier way to submit debugging information when you need help.

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.17.0
_Released on April 12, 2026_

##### **New Features**
* Release notes are now grouped by minor version for easier browsing. You can also click any release to view the full details on the official GitHub repository.

##### **Changes**
* Resolves an issue where Force Refresh unnecessarily contained WordPress.org plugin marketing assets.
* Updated plugin status messaging in the admin interface to better highlight available updates, pre-release builds, and debugging mode.
* Performance enhancements and bug fixes.

#### 2.16.2
_Released on April 8, 2026_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.16.1
_Released on March 10, 2026_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.16.0
_Released on February 24, 2026_

##### **Changes**
* Update minimum PHP version to 8.2.

#### 2.15.0
_Released on February 24, 2026_

##### **Changes**
* Update minimum WordPress version to 6.3.

#### 2.14.0
_Released on November 29, 2025_

##### **New Features**
* Add support for WordPress 6.9.

#### 2.13.2
_Released on August 29, 2025_

##### **Fixes**
* Resolves an issue where Force Refresh could fail to activate on sites running PHP 8.2.

#### 2.13.1
_Released on August 9, 2025_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.13.0
_Released on April 21, 2025_

##### **New Features**
* Add support for WordPress 6.8.

#### 2.12.1
_Released on January 12, 2025_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.12.0
_Released on October 28, 2024_

##### **New Features**
* Add support for WordPress 6.7.

#### 2.11.1
_Released on September 15, 2024_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.11.0
_Released on July 7, 2024_

##### **New Features**
* Add support for WordPress 6.6.

#### 2.10.2
_Released on May 27, 2024_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.10.1
_Released on March 24, 2024_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.10.0
_Released on March 24, 2024_

##### **New Features**
* Add support for WordPress 6.5.

##### **Fixes**
* Resolves an issue where missing build files showed an unclear activation error.

#### 2.9.4
_Released on February 10, 2024_

##### **Fixes**
* Resolves an issue where icons could fail to load in the admin UI.

#### 2.9.3
_Released on December 9, 2023_

##### **Fixes**
* Resolves an issue where the Release Notes modal did not load correctly.

#### 2.9.2
_Released on November 17, 2023_

##### **Fixes**
* Resolves an issue where the admin bar confirmation message did not include the selected refresh interval.
* Resolves an issue where the refresh button label in the WordPress admin bar was incorrect.
* Resolves an issue where search results pages could refresh continuously.
* Resolves an issue where refreshing an individual page or post did not save correctly.
* Resolves an issue where Admin Bar refresh settings were not saved correctly in the plugin options.

#### 2.9.1
_Released on November 10, 2023_

##### **Fixes**
* Resolves an issue where activating Force Refresh could cause a site to crash.

#### 2.9.0
_Released on November 10, 2023_

##### **New Features**
* Add support for WordPress 6.4.

#### 2.8.3
_Released on September 9, 2023_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.8.2
_Released on August 9, 2023_

##### **Fixes**
* Resolves an issue where release notes could display duplicate periods.
* Resolves an issue where release notes could break on sites running PHP 7.4.

#### 2.8.1
_Released on August 5, 2023_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.8.0
_Released on August 5, 2023_

##### **New Features**
* Add support for leaving plugin reviews from the admin UI.
* Add support for custom refresh intervals between thirty seconds and four hours.
* Add support for viewing plugin release notes from within the admin UI.

##### **Fixes**
* Resolves an issue where dismissed admin notifications could block interaction with the rest of the admin interface.
* Resolves an issue where logo animations in the admin interface did not run with the intended timing.

#### 2.7.0
_Released on July 26, 2023_

##### **New Features**
* Add support for WordPress 6.3.

#### 2.6.1
_Released on March 4, 2023_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.6.0
_Released on June 11, 2022_

##### **New Features**
* Add support for opening the troubleshooting page directly from the main admin screen.

##### **Fixes**
* Resolves an issue where the refresh instructions read awkwardly on sites without a configured site name.

#### 2.5.2
_Released on January 23, 2022_

##### **Fixes**
* Resolves an issue where the production release workflow shipped the beta JavaScript bundle instead of the production build.

#### 2.5.1
_Released on January 23, 2022_

##### **New Features**
* Add support for troubleshooting version checks that include development version strings.
* Update WordPress version requirements.

#### 2.5.0
_Released on January 8, 2022_

##### **New Features**
* Add support for showing an admin notice when the installed plugin version is out of date.

#### 2.4.0
_Released on December 4, 2021_

##### **New Features**
* Add support for debug logging during the refresh countdown when Debug Mode is enabled.
* Add support for a troubleshooting screen with debug information and a browser-console Debug Mode toggle.

##### **Fixes**
* Resolves an issue where the refresh flow could continue after an unsuccessful refresh request.
* Resolves an issue where refresh checks could fail for site visitors.

#### 2.3.0
_Released on March 7, 2021_

##### **Fixes**
* Resolves an issue where the admin options UI did not show the default 120-second interval as selected.
* Resolves an issue where the admin bar button label incorrectly said "Force Refresh Sites."

#### 2.2.0
_Released on November 29, 2020_

##### **New Features**
* Add support for WordPress 5.5.3.
* Add support for a Vue-powered admin UI in place of the legacy Handlebars interface.

##### **Fixes**
* Resolves an issue where per-page refresh controls did not work correctly for posts whose slugs contained encoded characters.

#### 2.1.6
_Released on September 29, 2020_

##### **Fixes**
* Resolves an issue where client refresh checks ignored the configured refresh interval.

#### 2.1.5
_Released on September 17, 2020_

##### **Fixes**
* Resolves issues running Force Refresh on sites using PHP 7.2.

#### 2.1.4
_Released on September 16, 2020_

##### **Fixes**
* Resolves an issue where pages without a stored refresh version could enter a refresh loop after activation.
* Resolves an issue where the admin panel did not display the default refresh interval as the selected option.

#### 2.1.3
_Released on September 16, 2020_

##### **Fixes**
* Resolves an issue where users without the Force Refresh capability could still request refreshes.

#### 2.1.2
_Released on September 7, 2020_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.1.1
_Released on September 7, 2020_

##### **Changes**
* Performance enhancements and bug fixes.

#### 2.1.0
_Released on October 19, 2018_

##### **New Features**
* Add support for requesting refreshes on custom post types.

#### 2.0.0
_Released on October 11, 2018_

##### **New Features**
* Add support for HTML templating with LightnCandy.

#### 1.1.2
_Released on February 28, 2018_

##### **Changes**
* Performance enhancements and bug fixes.

#### 1.1.1
_Released on February 28, 2018_

##### **Changes**
* Performance enhancements and bug fixes.

#### 1.0.0
_Released on October 5, 2017_

##### **New Features**
* Initial release.