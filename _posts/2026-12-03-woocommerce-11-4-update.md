---
title: "WooCommerce 11.4 Update: What to Test Before You Install"
description: "The WooCommerce 11.4 update is in beta, due the week of 14 December. It changes checkout webhooks, block hook timing and button styles. Test on staging."
read_time: "7 min read"
excerpt_text: "The WooCommerce 11.4 beta changes checkout draft webhooks, the timing of some block hooks and the look of Cart and Checkout buttons. Here is what to test on staging before the release reaches your live store."
date: 2026-12-03 13:47:00 +0530
tags: [woocommerce, maintenance, checkout, debugging]
cta_title: "Want WooCommerce releases tested before they reach your live store?"
cta_text: "The Care Plan covers updates tested on staging first, a full regression pass and a written update each cycle."
cta_url: /care-plan/
cta_label: "See the Care Plan"
image:
  path: /assets/imgs/blog/og-woocommerce-11-4-update.png
  width: 1200
  height: 630
  alt: "WooCommerce 11.4 Update: What to Test Before You Install"
---

The WooCommerce 11.4 update is in beta, with release week set for 14 December 2026. It is a feature release, not a security release, so there is no reason to rush it onto a live store. There are several reasons to test it first: it changes which webhooks fire during checkout, it moves the timing of some block hooks, and it can change how your Cart and Checkout buttons look without anyone editing a page.

Everything below comes from two WooCommerce developer blog posts, the [11.4 pre-release post](https://developer.woocommerce.com/2026/12/01/woocommerce-11-4-pre-release/) (1 December) and the [block integration hook timing advisory](https://developer.woocommerce.com/2026/12/03/block-integration-hook-timing-11-4/) (3 December), plus the WooCommerce source on GitHub. I read them on 3 December 2026. At that point WordPress.org still listed 11.3.1 as the current version, so 11.4 has not shipped and the beta notes can still change. I have not run the beta myself.

## What is confirmed about the WooCommerce 11.4 update

The pre-release post describes 11.4 as available for testing in beta, with the final release planned for the week of 14 December. Headline features include filters inside any Product Collection block, an AI Shopping settings screen, many new Abilities API actions and a Site Health check for oversized HPOS order metadata. None of those need action from you before the release.

The items that can affect an existing store are in the "developer advisories" part of the post. They are worth reading even if you are not a developer, because several change behavior silently.

## Who needs to care

A store with a standard theme, a few maintained plugins and no custom code is the least exposed. The groups with real work to do:

- **Stores whose order webhooks feed another system**, such as an ERP, a helpdesk or a failed-checkout recovery tool.
- **Stores using the Checkout block with custom CSS or a theme that styles buttons**.
- **Stores with custom code or a developer-built plugin** that hooks into WooCommerce blocks, imports products from CSV or creates product attributes in code.
- **Agencies and extension authors**, who should read each advisory in full.

## Checkout webhooks stop firing for draft orders

This is the item I would test first. When a shopper clicks Place order in the Checkout block, WooCommerce creates the order with a `checkout-draft` status and saves it several times while it validates. Before 11.4, those saves sent an "Order updated" webhook with `"status": "checkout-draft"`, and it arrived before "Order created". The notes say the order moves to `pending` right before payment, and that is when "Order created" is sent.

In 11.4, order webhooks are no longer sent for `checkout-draft` orders. The source agrees: the webhook class in WooCommerce trunk now lists `CHECKOUT_DRAFT` next to the draft, auto-draft and new statuses it already skipped. The notes spell out the consequences:

- A tool that tracked failed checkouts by watching for "Order updated" with the `checkout-draft` status will stop receiving those events.
- If Place order fails while the order is still a draft, no order webhook is sent at all.
- The order of events changes for Checkout block orders: "Order created" first, then "Order updated" for the payment result.
- The classic shortcode checkout is unchanged.

If your webhook consumer only cares about real orders, nothing needs to change. If an abandoned-checkout or fraud tool relies on drafts, ask its vendor or test it on staging. A failed order should still show up under WooCommerce > Orders > Drafts, so you can compare what the store has with what the tool received.

## Block hook timing: lazy loading can skip your callback

The advisory says WooCommerce 11.4 and 11.5 introduce lazy loading for many Cart, Checkout, order confirmation and product blocks. They are still registered on `init`, but they are only instantiated when they render on the front end. The practical effect, in the advisory's words: the `woocommerce_blocks_{block_name}_block_registration` hooks for those blocks now fire during rendering, "so a request that never renders the block may never fire its hook."

The mini-cart, cart and checkout block registration hooks are named as unaffected. The affected ones include blocks such as the cart totals, order summary, line items and checkout billing address blocks.

This matters for developers. If a plugin or theme attaches setup code to one of the affected hooks and expects it to run on every request, it may now run later or not at all. The advisory's advice is to search your code for `woocommerce_blocks_` followed by a block name and `_block_registration`, and to move any setup that must happen early to an earlier hook such as `init`. For a store owner without a developer, the advisory suggests this staging test: add an item from a product page, open the Mini-Cart, place a test order, check the confirmation page and the Site Editor customizations, and look for JavaScript errors.

## Cart and Checkout buttons follow your global button styles

From 11.4, the Proceed to Checkout and Place Order buttons follow the theme's global button styles, including styles from `theme.json` and Styles > Blocks > Button in the Site Editor. The notes warn that this "can alter the appearance of existing stores without changes to their Cart or Checkout content."

This is not a break in the technical sense, but it is a conversion risk. A store with custom button CSS could see a different color, padding or border on the buttons that matter most. Compare the Cart and Checkout pages on staging at desktop and mobile widths before and after the update, and look at the button in its hover and disabled states too.

## Smaller changes that bite specific stores

- **Default payment method.** A new `woocommerce_default_payment_method` filter lets a store start checkout with no payment method selected, or a specific one. There is no admin setting, so a store only changes if code uses the filter. With nothing preselected, a shopper who skips the choice sees "Please select a payment method." If you add this on purpose, test every gateway, including express payment buttons.
- **Products per page.** On block themes, a new Products per page setting is saved in `woocommerce_catalog_products_per_page` and applied through `loop_shop_per_page` at priority 20. The notes say existing stores keep their current page size until the merchant changes it. Custom code that sets the page size at the default priority will lose to it once a value is saved.
- **CSV product imports.** A "Date sale price ends" value with no time is now read as 23:59:59 on that day, not midnight at its start. If your team worked around the old behavior by listing the day after the last sale day, a re-import after the update can make the sale run a day longer. Relationship SKUs (upsells, cross-sells, grouped products) are also resolved row by row, so put rows that create SKUs before rows that reference them.
- **Attributes created in code.** `wc_create_attribute()` and `wc_update_attribute()` now register the `pa_` taxonomy immediately, and creating an existing slug returns a `WP_Error` instead of a duplicate row. Importers and migration scripts should handle that error.
- **Manufacturer part numbers.** Built-in MPN fields arrive for products and variations. An extension that already stores MPNs should be checked for a clash.

## A safe order for the update

1. Do not install the beta on a store that takes orders. Use staging, or the WooCommerce Beta Tester plugin on a non-production copy.
2. Wait for the final release notes in release week and recheck anything above that you depend on.
3. Take a full backup, copy the live store to staging and update there.
4. Run your checkout test with each payment method you offer, then a failed payment, a refund from the admin, a coupon, and a guest order. Confirm what your webhook consumers received.
5. Review the PHP error log and the browser console on the Cart and Checkout pages.
6. Update live outside peak hours, and not on a Friday, since a webhook or button problem found late is harder to staff.

For the general staging method, see [how to update WooCommerce plugins safely]({{ '/blog/update-woocommerce-plugins-safely-staging/' | relative_url }}). If a test fails and you cannot tell which plugin is responsible, [finding a plugin conflict without taking the live site down]({{ '/blog/woocommerce-plugin-conflict-without-downtime/' | relative_url }}) shows how to narrow it down. The previous feature release is covered in [what to test before WooCommerce 11.3]({{ '/blog/woocommerce-11-3-update/' | relative_url }}).

A last note on timing: a feature release is often followed by a patch release, so recheck the [WooCommerce developer blog](https://developer.woocommerce.com/) when 11.4 lands and again about a week later.
