=== Cinza Slider ===
Contributors: madebycinza, razorfrog
Tags: slider, slideshow, carousel, metafizzy, flickity
Requires at least: 5.2
Tested up to: 7.1
Requires PHP: 7.2
Stable tag: 1.3.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A minimal slider plugin built with Flickity.

== Description ==
Cinza Slider is a minimal slider plugin built with <a href="https://flickity.metafizzy.co/" target="_blank">Flickity</a> by Metafizzy. It makes lightweight and flexible sliders that can be easily customized with CSS.

Visit our website to view the <a href="https://cinza.io/plugin/cinza-slider/" target="_blank">plugin demo</a>.

For autoplay sliders, an optional Play/Pause button lets visitors stop and restart the slideshow. Enable it under Options > Navigation in the slider editor. It is disabled by default and appears only when autoplay is enabled and there are at least two slides.

== Installation ==
Upload the Cinza Slider plugin to your WordPress site, activate it, and start creating sliders.

== Screenshots ==
1. Global slider settings
2. Slide cell fields
3. Optional Play/Pause button in the bottom-right corner

== Changelog ==

= 1.3.4 =
*Release Date – 7th October, 2026*

* Added an optional, keyboard-accessible Play/Pause button in the bottom-right corner
* The new control is disabled by default and requires autoPlay and at least two slides
* Kept existing slider settings, autoplay looping and click/tap behavior unchanged
* Kept explicitly paused sliders stopped when the browser tab becomes visible again
* Prevented duplicate controls after slider destruction and reinitialization
* Added direct-access protection to included PHP files
* Tested with WordPress 7.1.3

= 1.3.3 =
*Release Date – 24th July, 2026*

* Fixed autoPlay still stopping permanently after a tap on mobile when pauseAutoPlayOnHover is disabled

= 1.3.2 =
*Release Date – 9th July, 2026*

* Fixed autoPlay stopping permanently after a click when pauseAutoPlayOnHover is disabled
* WP 7.0 compatibility test

= 1.3.1 =
*Release Date – 9th December, 2025*

* Security fixes
* WP 6.9 compatibility test

= 1.3.0 =
*Release Date - 22nd October, 2024*

* WP 6.6.2 compatibility test

= 1.2.9 =
*Release Date - 20th February, 2024*

* Minor CSS accessibility fix

= 1.2.8 =
*Release Date - 14th February, 2024*

* Disabled single post frontend in register_post_type
* WP 6.4.3 compatibility test

= 1.2.7 =
*Release Date - 21st December, 2023*

* Fixed rfAccessibility tab index
* WP 6.4.2 compatibility test

= 1.2.6 =
*Release Date - 12th December, 2023*

* Added alt text to images

= 1.2.5 =
*Release Date - 1st August, 2023*

* Fixed lazyLoad option

= 1.2.4 =
*Release Date - 26th July, 2023*

* Added lazyLoad option

= 1.2.3 =
*Release Date - 16th June, 2023*

* Minor interface improvements

= 1.2.2 =
*Release Date - 19th May, 2023*

* Fixed image size / <picture> conflict

= 1.2.1 =
*Release Date - 18th April, 2023*

* Added mfAccessibility and rfAccessibility options for frontend accessibility
* Added better support for <PICTURE> tag syntax
* Updated how setGallerySize and adaptiveHeight work together
* Updated backend style and made accessibility improvements
* Convert backend checkboxes into toggles
* WP 6.2 compatibility test

= 1.2.0 =
*Release Date - 27th January, 2023*

* Cinza website and demo URLs update
* WP 6.1.1 compatibility test

= 1.1.4 =
*Release Date - 9th December, 2022*

* Added Gradient overlay browser compatibility
* Disabled single posts
* Backend responsiveness improvements

* WP 6.1 compatibility test

= 1.1.3 =
*Release Date - 7th November, 2022*

* WP 6.1 compatibility test

= 1.1.2 =
*Release Date - 20th October, 2022*

* Added Developers meta box
* Updated backend CSS
* Updated plugin WP Repo assets
* PHP v8.0 tests and fixes

= 1.1.1 =
*Release Date - 15th September, 2022*

* Improved meta field validations
* Added condition to check if Rank Math is active before filter exclude_post_type
* Added new Rank Math filter set robots to noindex nofollow

= 1.1.0 =
*Release Date - 17th August, 2022*

* PHP 8 warning fixes

= 1.0.9 =
*Release Date - 4th August, 2022*

* Fixed static layer

= 1.0.8 =
*Release Date - 3rd August, 2022*

* Added hash navigation option with Flickity hash v1.0.4 (modified from v1.0.3)
* Updated flickity.pkgd.min.js from v2.2.2 to v2.3.0
* Fixed slider cell ID

= 1.0.7 =
*Release Date - 17th June, 2022*

* PHP 8 compatibility test
* Added unique ID for each slider cell
* updated shortcode validations

= 1.0.6 =
*Release Date - 16th June, 2022*

* Fixed frontend js draggable error
* Fixed backend style

= 1.0.5 =
*Release Date - 1st June, 2022*

* WP 6.0 compatibility test

= 1.0.4 =
*Release Date - 25th May, 2022*

* Custom Post Type and shortcode fixes

= 1.0.3 =
*Release Date - 25th May, 2022*

* UI/UX improvements

= 1.0.2 =
*Release Date - 22nd December, 2021*

* Minor bug fixes

= 1.0.1 =
*Release Date - 22nd December, 2021*

* Minor bug fixes

= 1.0.0 =
*Release Date - 15th December, 2021*

* First release!

== Upgrade Notice ==

= 1.3.4 =
Adds an optional Play/Pause button, disabled by default. Enable it per slider under Options > Navigation. Tested with WordPress 7.1.3.
