---
title: "WordPress Plugin Compatibility Tests: What They Don't Cover"
description: "WordPress core now runs automated plugin compatibility tests on popular plugins. See what the checks cover, what they miss, and what your store must test."
read_time: "7 min read"
excerpt_text: "WordPress core added an automated smoke test that boots popular plugins against upcoming releases. It is a useful signal, but it cannot tell you whether your checkout still works. Here is the gap and how to close it."
date: 2026-12-08 13:46:00 +0530
tags: [wordpress, woocommerce, maintenance, debugging]
cta_title: "Want updates tested against your real checkout before they go live?"
cta_text: "The Care Plan covers updates tested on staging first, a full regression pass and a written update each cycle."
cta_url: /care-plan/
cta_label: "See the Care Plan"
image:
  path: /assets/imgs/blog/og-wordpress-plugin-compatibility-tests.png
  width: 1200
  height: 630
  alt: "WordPress Plugin Compatibility Tests: What They Don't Cover"
---

WordPress core now runs automated plugin compatibility tests: a workflow that installs popular plugins from the WordPress.org directory on a release candidate and checks that none of them throws a fatal error. That is good news for the ecosystem, and it does not replace testing your own store. A plugin can pass the check and still break your checkout, because the check never places an order.

This matters now because WordPress 7.2 is scheduled for 8 December 2026, and the first run of the new workflow against 7.2 RC4 reported that all 250 plugins tested passed. Here is what that result does and does not tell a store owner.

## What the WordPress plugin compatibility tests actually do

The workflow was announced by Adam Silverstein in a [core post on 3 December 2026](https://make.wordpress.org/core/2026/12/03/testing-popular-plugins-against-new-versions-of-wordpress/). The post says it was prompted by sites that threw fatal errors after WordPress 7.1 shipped, which core's own PHPUnit and end-to-end suites did not catch, because those suites test core and not third-party plugins.

From that post and the [workflow file in wordpress-develop](https://github.com/WordPress/wordpress-develop/blob/trunk/.github/workflows/plugin-compatibility.yml), the method is:

1. Fetch the most popular plugins by install count from the plugin directory when the run starts. Scheduled runs use the top 100, and a manual run can use up to 1,000.
2. For each plugin, install a fresh WordPress at the chosen version, plus anything the plugin lists under `Requires Plugins`.
3. Activate the plugin, request the front page and `wp-login.php`, and look for fatal and parse errors in the response and in `debug.log`.
4. Reset to a clean install before the next plugin, so one broken plugin cannot hide another.

A plugin that cannot be downloaded, or that core refuses to activate because its PHP or WordPress requirements are not met, is marked skipped rather than failed. The 7.2 RC4 run used PHP 8.5 and MySQL 9.7, covered the 250 most popular plugins and took about four minutes.

The workflow also runs weekly against the nightly build, and anyone can dispatch it for a specific version and a specific list of plugin slugs.

## What a pass does not tell you

The post is open about the limits, and each one maps to a real store risk:

- **One plugin at a time.** Plugins are tested alone. Most plugin conflicts come from two or more plugins touching the same hook, template or script, and that is exactly the case this test cannot see. Your store runs a combination nobody else has.
- **Installed, not configured.** A payment gateway with no API keys behaves differently from one that is live. Shipping zones, tax rules, subscriptions and membership rules are all configuration, and none of it exists in the test site.
- **Boot check, not behavior check.** The pass condition is "no fatal error on the front page and login page." Nothing adds a product to a cart, applies a coupon, pays or refunds.
- **WP-Cron is disabled.** The test site runs with `DISABLE_WP_CRON` set to true, so scheduled callbacks do not run. A store depends on scheduled work such as renewal payments, abandoned-cart emails and cleanup tasks. Whether those still run after an update is not tested.
- **One PHP and one database version.** PHP 8.5 and MySQL 9.7 may not match your host. A deprecation or removed function that only bites on your PHP version will not appear.
- **Directory plugins only.** Only plugins from the WordPress.org directory are tested. Premium extensions, paid gateways, and anything your agency or developer wrote for you are outside it.
- **Single site only.** Multisite is not yet covered.

The core post itself says manual confirmation is still needed, so this is a first filter, not a certificate.

## "Tested up to" is a claim, not a test result

Plugin authors set the `Tested up to` field in their readme. It says the author believes the plugin works with that WordPress version. It does not say how the author tested it, and it is often updated shortly before a release. As of 8 December, the WordPress.org listing for WooCommerce 11.3.1 shows `Tested up to: 7.1.5`, which is the current WordPress release, because 7.2 has not shipped yet. Expect that label to move after 7.2 is out, and treat it as a prompt to test, not as permission to update.

For a store, I would read the label this way: a plugin that is two or more WordPress versions behind its `Tested up to` is a flag to look at before updating core. A plugin that matches the new version tells you the author looked at it, nothing more.

## How a store owner can use the new tooling

You do not have to be a core contributor to benefit from it.

- **Check the plugins you depend on.** If a plugin you use is in the WordPress.org directory, the core post describes a local script that runs the same check. From a `wordpress-develop` checkout with Docker running, the script header gives this form: `tools/plugin-compatibility/test-plugins.sh --wp-version=nightly woocommerce classic-editor`. Swap in your own plugin slugs and a release candidate version. This is a job for a developer or your maintenance provider, not something to run on your live server.
- **Ask your developer or host whether they use it.** A maintenance provider can run it against the plugins you use as one early filter before an update reaches staging.
- **Report failures properly.** The post asks for feedback on the make.wordpress.org post and on Trac ticket 65920. A failing plugin should also go to its own author.

## What your store still needs to test

The passing run narrows the unknowns. It does not remove them. Before a WordPress core update reaches a live store, I would still run these on a staging copy that matches your live plugins, theme, PHP version and payment gateway settings:

1. **Full checkout with every payment method you offer**, plus one failed payment and one refund from the admin.
2. **A guest order and a logged-in order**, with a coupon and with a shipping method that changes the total.
3. **The order and customer emails**, including that they arrive and render.
4. **Scheduled tasks.** If you sell subscriptions or memberships, check that the next renewal is queued and that background jobs still run. In WooCommerce, check the scheduled actions list for failed or past-due items.
5. **The PHP error log and the browser console** on the shop, cart, checkout and account pages.
6. **Any custom code or premium plugin**, since the compatibility workflow never saw it.

Take a full backup before touching the live store, and update outside peak hours. For the staging method in detail, see [how to update WooCommerce plugins safely]({{ '/blog/update-woocommerce-plugins-safely-staging/' | relative_url }}). If a test fails and the cause is unclear, [finding a plugin conflict without taking the live site down]({{ '/blog/woocommerce-plugin-conflict-without-downtime/' | relative_url }}) shows how to narrow it down. The checklist specific to this release is in [what WooCommerce stores should test before WordPress 7.2]({{ '/blog/wordpress-7-2-woocommerce-update-checklist/' | relative_url }}).

## What to watch next

The core post mentions a follow-up pull request to test the entire plugin directory, and suggests that plugin authors run the script in their own CI against nightly and RC builds. If your key plugins publish that they do this, it is a good sign. Recheck the core post and the WordPress news feed after 7.2 ships, since the numbers above come from the RC4 run and may change.
