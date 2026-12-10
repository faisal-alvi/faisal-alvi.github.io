---
title: "WordPress 7.2 Is Out: Should Your WooCommerce Store Update?"
description: "WordPress 7.2 shipped on 8 December and WooCommerce 11.4 follows next week. What the release data shows, what to wait for, and how to sequence both updates."
read_time: "7 min read"
excerpt_text: "WordPress 7.2 is live, WooCommerce 11.4 arrives next week, and the plugin's tested-up-to label still says 7.1. Here is what is verified today and a safe order for the two updates."
date: 2026-12-10 13:45:50 +0530
tags: [woocommerce, wordpress, maintenance]
cta_title: "Two major updates in one week and a live store?"
cta_text: "The Care Plan covers updates tested on staging first, a full regression pass and a written update each cycle."
cta_url: /care-plan/
cta_label: "See the Care Plan"
image:
  path: /assets/imgs/blog/og-wordpress-7-2-released-update-woocommerce-store.png
  width: 1200
  height: 630
  alt: "WordPress 7.2 Is Out: Should Your WooCommerce Store Update?"
---

WordPress 7.2 is out, and for most WooCommerce stores the right answer this week is: not on the live site yet. Test it on staging, wait for WooCommerce 11.4 to land, and update the two one at a time. Nothing in the release data forces a rush. The one thing worth checking today is whether your site would install 7.2 on its own.

This was checked on 10 December 2026 against the [WordPress.org update APIs](https://api.wordpress.org/core/version-check/1.7/), the [WordPress 7.2 "Vince" announcement](https://wordpress.org/news/2026/12/vince/), the [WooCommerce 11.4 pre-release post](https://developer.woocommerce.com/2026/12/01/woocommerce-11-4-pre-release/) and the WooCommerce readme on GitHub. Recheck it on the day you plan to update, because the facts below will move within days.

## What is verified about WordPress 7.2 today

The release was announced on 8 December 2026. The core update API now offers 7.2 as the upgrade and lists it as "latest" in its version status check. The announcement describes a new default theme called Ipsum, emoji reactions in Notes and a refreshed set of admin icons. The API still lists PHP 7.4 and MySQL 5.5.5 as the minimums, so 7.2 does not force a PHP change.

For the technical detail on image uploads, `/random/`, jQuery Migrate and the REST changes, the [WordPress 7.2 test plan from last week]({{ '/blog/wordpress-7-2-woocommerce-update-checklist/' | relative_url }}) was written from the release candidates and the field guide. I am not repeating it here. This post is about the decision and the order of work.

## Is WooCommerce marked as compatible with WordPress 7.2?

Not yet, in the label sense. The plugin directory API reports WooCommerce 11.3.1 as "tested up to" 7.1.5, and the readme in the [WooCommerce repository](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/readme.txt) says "Tested up to: 7.1" with "Requires at least: 7.0". Version 11.3.1 is still the current stable release.

Read that carefully. The label is the plugin authors' statement about what they have tested, and it is normally updated in a release, not on the day WordPress ships. A missing 7.2 label does not mean WooCommerce breaks on 7.2, and an eventual 7.2 label will not mean your own plugin mix works. It does mean you will not find the vendor's confirmation today, so your staging test is the only evidence you have.

The core team ran a [new compatibility test across popular plugins](https://make.wordpress.org/core/2026/12/03/testing-popular-plugins/) before release, which I covered in [what WordPress plugin compatibility tests do not cover]({{ '/blog/wordpress-plugin-compatibility-tests/' | relative_url }}). It is useful, but it says nothing about your gateway, your theme or your custom code together.

## Why not update both this week

WooCommerce 11.4 is in beta, with release scheduled for the week of 14 December 2026. The pre-release post lists changes that affect how a store looks and behaves:

- Cart and Checkout buttons now follow global button styles, so custom button CSS may render differently.
- Stores can start checkout with no payment method preselected, if they use the new filter. Stores that do not use it keep the current behaviour.
- The Product Filters block needs to sit inside its Product Collection, and existing pages with filters outside may need editing.
- Date-only sale end dates in CSV product imports now end at 23:59:59 on that day.

I covered these in the [WooCommerce 11.4 test checklist]({{ '/blog/woocommerce-11-4-update/' | relative_url }}). The point here is timing. If you install WordPress 7.2 and WooCommerce 11.4 within the same few days and the checkout looks wrong afterwards, you have two suspects instead of one. Staging tests are valuable because they isolate cause, and stacking updates throws that advantage away.

## A safe order to update WordPress 7.2 and WooCommerce

1. **Check whether 7.2 will install itself.** Open **Dashboard > Updates** and read the sentence at the top. The auto-updater source says new installs on WordPress 5.6 or later update to major versions automatically by default, and older sites can opt in. If your site is set to take major versions and you want to choose the moment, switch to maintenance and security releases only. Hosts can override this, so ask yours if the screen and behaviour differ.
2. **Stay on the current branch for now.** The API still offers 7.1.5, 7.0.9 and 6.9.12 as automatic updates, and its stable check marks 7.1.5 "outdated" but not "insecure". Earlier 7.1 builds up to 7.1.4 are marked insecure, so if you are on one of those, take 7.1.5 first. That is a security update and is a different decision from adopting 7.2. See the [7.1.5 security update checklist]({{ '/blog/wordpress-7-1-5-security-update-woocommerce/' | relative_url }}).
3. **Test 7.2 on a fresh staging copy** with your current plugin versions, and run checkout with every active payment method.
4. **Wait for WooCommerce 11.4 and its release notes.** Then test 11.4 on staging on its own.
5. **Update live one change at a time,** in a quiet hour with a restorable backup, and not during a promotion. Which one first is your call. I would put WordPress first if staging passes cleanly, then WooCommerce a few days later.

The [staging workflow for plugin updates]({{ '/blog/update-woocommerce-plugins-safely-staging/' | relative_url }}) has the longer procedure, including backups.

## When I would not wait

Waiting makes sense because 7.2 is a feature release, not a security fix. As far as I can verify, the announcement does not describe it as one. If a later 7.2.x release carries security fixes, that changes the calculation, and the version status check above is the quickest way to see it, because versions it marks "insecure" are the ones to leave.

The other exception is a site that already auto-updates majors with no staging in place. There, 7.2 may arrive regardless, so the useful work today is a backup and a plan to test checkout immediately after.

## Mistakes I would avoid

- Treating the plugin directory's "tested up to" label as a pass or fail result.
- Updating WordPress and WooCommerce in one maintenance window to "save time".
- Testing only the homepage and the shop page. Place a real order through every payment method on staging, then read the PHP error log.
- Testing staging with last month's copy of the database.

## What to recheck next

Watch for the WooCommerce 11.4 release notes and whether its readme moves the "Tested up to" value to 7.2. If you manage several stores, a short written record of each site's WordPress, WooCommerce and PHP versions makes it much easier to see which stores sit where when a security advisory arrives.

If you would rather have someone sequence both updates, run the tests and send a written result, that is what the Care Plan below covers.
