---
title: "WordPress 7.2 WooCommerce Update: What to Test First"
description: "WordPress 7.2 is due 8 December 2026. What changes for WooCommerce stores, which settings can update your site on their own, and a staging test plan."
read_time: "9 min read"
excerpt_text: "WordPress 7.2 is scheduled for 8 December 2026, and WooCommerce's own readme does not list it as tested yet. Here is what changes for a store and how to test it on staging this week."
date: 2026-12-01 13:46:30 +0530
tags: [woocommerce, wordpress, maintenance, debugging]
cta_title: "Want WordPress 7.2 tested against your store before it goes live?"
cta_text: "The Care Plan covers updates tested on staging first, a full regression pass and a written update each cycle."
cta_url: /care-plan/
cta_label: "See the Care Plan"
image:
  path: /assets/imgs/blog/og-wordpress-7-2-woocommerce-update-checklist.png
  width: 1200
  height: 630
  alt: "WordPress 7.2 WooCommerce Update: What to Test First"
---

WordPress 7.2 is scheduled for release on 8 December 2026, and the question for a WooCommerce store owner is simple: do not let WordPress 7.2 reach your live store untested. You have about a week. Copy the store to staging, install the release candidate there, and run checkout, image uploads and your admin screens before the final version arrives. Check, too, whether your site is set to install major versions by itself.

Everything below comes from the [Release Candidate 3 announcement](https://wordpress.org/news/2026/11/wordpress-7-2-release-candidate-3/) of 24 November, the developer notes on [Make WordPress Core](https://make.wordpress.org/core/2026/11/20/wordpress-7-2-field-guide/), and the WordPress and WooCommerce source on GitHub, all read on 1 December 2026. A release candidate can still change before the final build, so recheck the details on release day.

## Is WordPress 7.2 compatible with WooCommerce?

Nobody can answer that for your store yet, and the official labels do not settle it either. The `readme.txt` in the [WooCommerce repository](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/readme.txt) lists "Tested up to: 7.1" and "Requires at least: 7.0" for version 11.3.1. The plugin directory API reported 7.1.5 as the tested version on 1 December. Neither mentions 7.2, which is normal for a release that has not shipped.

A "tested up to" label is a signal from the plugin author, and it is only about that one plugin. Your store is WooCommerce plus a payment gateway, a shipping plugin, a theme, perhaps a subscriptions or membership extension, and custom code. Any of those can be the piece that does not like a new core version. The label arriving later does not tell you your mix works, and its absence does not tell you it fails.

PHP is a separate question. WordPress 7.2 keeps the minimum at PHP 7.4, and the core team says it is fully compatible with PHP 8.6 (released 19 November) as of Beta 5. Do not treat that as a reason to change PHP in the same week. Core being ready says nothing about your plugins. If your host is on an older PHP, the [PHP 8.4.28 security update checklist]({{ '/blog/php-8-4-28-security-update-woocommerce/' | relative_url }}) covers that move separately, and doing one change at a time is what lets you find the cause when something breaks.

## Will WordPress 7.2 install itself?

It might. The auto-updater source says minor releases have installed in the background by default since WordPress 3.7, and that "new installs on WordPress 5.6 or higher will also auto-update major versions by default". Older sites can opt in. So whether 7.2 arrives without anyone clicking depends on how and when your site was set up, what your host does, and whether a developer changed the setting.

Open **Dashboard > Updates**. WordPress shows one of two sentences there: "This site is automatically kept up to date with each new version of WordPress" or "This site is automatically kept up to date with maintenance and security releases of WordPress only." The first means a major version can install itself. If you want to choose the moment, use the link that switches to maintenance and security releases only. Some hosts and deployment setups override this with the `AUTOMATIC_UPDATER_DISABLED` constant or filters, so a host that manages updates may behave differently from what the screen says. Ask them if you are not sure.

I covered how background updates differ for core and extensions in [WooCommerce automatic security updates: what still needs you]({{ '/blog/woocommerce-automatic-security-updates/' | relative_url }}).

## Test WordPress 7.2 on staging this week

The release announcement says not to run release candidates on production. It lists these ways to test: the WordPress Beta Tester plugin on the "Bleeding edge" channel with the "Beta/RC Only" stream, a direct download, or WP-CLI with `wp core update --version=7.2-RC3`.

1. **Make a fresh staging copy** of the live store, files and database. A staging site from last month has old plugin versions and tells you little.
2. **Back up staging anyway.** Rolling back core by hand is slower than restoring a backup.
3. **Update plugins to their current versions first**, then core to 7.2-RC3, so you test what you would actually run on release day.
4. **Turn on debugging on staging only:** `WP_DEBUG` and `WP_DEBUG_LOG` set to true, and read the log after each test, not only the screen.
5. **Keep payment gateways in test mode** and keep staging out of search results and out of any live order or email integrations.

The [staging workflow for updating WooCommerce plugins]({{ '/blog/update-woocommerce-plugins-safely-staging/' | relative_url }}) has the longer version. If staging breaks, the [plugin conflict method that does not take the live site down]({{ '/blog/woocommerce-plugin-conflict-without-downtime/' | relative_url }}) narrows down which plugin is responsible.

## What changes in 7.2 that can touch a store

The field guide lists a long set of developer changes. Most affect only people building editor tools. These are the ones I would map to a store.

**Image uploads in the media library.** WordPress 7.1 introduced client-side image processing in the block editor: the browser generates the smaller sizes instead of the server. Version 7.2 extends it to the Media Library grid, the Add New Media File screen and the media modal, which is the picker behind featured images and product images. The developer note says it is supported in Chromium browsers (Chrome and Edge 137 or later), needs more than 2 GB of device memory, and falls back to server-side processing in Firefox and Safari or when requirements are not met. So two staff members on different browsers can now produce thumbnails by different routes. The settings filters `big_image_size_threshold`, `image_strip_meta` and `image_max_bit_depth` still apply to the browser path. Test: upload a product image and a gallery image in Chrome and again in Firefox or Safari, then confirm every size exists and the shop grid, product page and cart thumbnails look right. Also upload an animated GIF or WebP if you use them, since 7.2 now generates animated sub-sizes.

**Admin icons.** The admin menu and admin bar switch from Dashicons font glyphs to inline SVG icons. Most plugins keep working, but the developer note says custom admin color schemes and CSS that targets Dashicons pseudo-elements may need updates. Look at the admin menu as a shop manager, not only as an administrator, and note any plugin menu with a missing or oddly placed icon.

**jQuery Migrate 3.6.0.** WordPress 7.2 ships this version to help developers find code that jQuery 4 will break. It does not include jQuery 4. The stated plan is jQuery 4 tentatively in 7.3, and Migrate switched off by default at the end of 2027, in 7.5 or 7.6. For a store this is a heads-up for old checkout customisations, sliders and theme scripts. Open the browser console on the cart and checkout pages and look for jQuery Migrate warnings. Which Migrate build loads affects how much it logs, so if the console says nothing, ask a developer to repeat the test on staging with `SCRIPT_DEBUG` on. I would not treat a warning as an outage. It is a to-do for the next year.

**Comments and product reviews.** WooCommerce stores reviews as WordPress comments, as the [WooCommerce comments class](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/includes/class-wc-comments.php) shows. In 7.2 the REST comments endpoint treats its `status` parameter as an array instead of a string. If a review plugin, mobile app or integration reads or moderates reviews through the REST API, test that. Everyone else just needs to submit, approve and display a review.

**Revisions through REST.** Revision and autosave responses now include only metadata registered for revisions. This matters to custom editing tools that expect to get other meta back, and it is more relevant to agency-built extensions than to a standard store.

**The database connection.** WordPress 7.2 adds `NO_BACKSLASH_ESCAPES` to the SQL modes it turns off for its own connection, because WordPress relies on backslashes for escaping. The change applies to the WordPress session only and does not touch the server setting. It mostly fixes odd behaviour on hosts that enable that mode, but note it if you run custom SQL.

**Interactivity API removals.** `data-wp-ignore`, two-hyphen directive identifiers and negated function references are removed. Custom blocks and theme code that depend on them need updating. I did not check which of these WooCommerce's own blocks use, so test your cart and checkout blocks and any custom block explicitly.

**The editor.** The post inspector is now built with DataForm, plugin menu items in the editor move into a Panels submenu, and several `@wordpress/components` pieces are deprecated, with removal scheduled for 7.4. If you run custom editor plugins or automated browser tests that target old selectors, expect to touch them.

## One new feature to decide about: /random/

WordPress 7.2 adds a `/random/` URL that redirects a visitor to a random published item. Per the developer note, a post type takes part through a `randomable` argument. In the 7.2 source, if a post type does not set it, the default is true only when the type is publicly queryable and has an archive. Posts are on by default, pages and attachments are off.

WooCommerce registers products as publicly queryable, with a shop archive when its conditions are met (the [post types code](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/includes/class-wc-post-types.php) sets `has_archive` from your shop page). My reading is that products can therefore take part on a typical store. I have not tested it, so check it on staging: visit `/random/` several times and see where it sends you. If it lands on products you do not want sent to cold visitors, such as hidden catalogue items or discontinued ones, the `wp_enable_random_content_redirect` filter turns the feature off. Also confirm that your cache or CDN rules treat `/random/` as a redirect, not a page to store.

## The regression test for a WordPress 7.2 update

Run this on staging, with error logging on:

- Add to cart, change quantity, apply a coupon, and complete checkout with every active payment method. Confirm the order exists, its status is right, and the customer and admin emails arrive.
- Log in as a customer, open an order and download a file if you sell downloads.
- Log in as a shop manager. Open orders, edit a product, upload images in two browsers, change a stock level.
- Submit, approve and view a product review.
- Open the cart and checkout in a private window on a phone-sized screen, and watch the browser console.
- Visit `/random/`, the shop page, a category page and search.
- If you run subscriptions or memberships, trigger a renewal or a restricted-content visit.
- Read the PHP error log and look for new notices and deprecations.

## What I would do

Treat 8 December as the date the update becomes available, not the date you must install it. I would stage-test the release candidate now, rerun the tests against the final release on the day, and update live in a quiet hour with a restorable backup, not in the first hours of release when the first reports of problems come in. I would not do it on a day when your store runs a promotion.

The [7.1.5 security update]({{ '/blog/wordpress-7-1-5-security-update-woocommerce/' | relative_url }}) is a reminder that security fixes arrive on their own schedule. Until you move, keep your current branch on its latest fixed build.

If your plugin set includes anything custom, or anything abandoned, that is where I would spend the staging hours. If you want someone else to sequence the update, run these tests and report the result in writing, that is what the Care Plan below covers.
