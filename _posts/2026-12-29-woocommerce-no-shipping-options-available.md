---
title: "WooCommerce No Shipping Options Available: What to Check"
description: "WooCommerce no shipping options available at checkout? Check the matched zone, enabled methods, shipping countries, free shipping rules and cached rates."
read_time: "8 min read"
excerpt_text: "When WooCommerce says there are no shipping options available, the store usually has a rule that matched the customer's address but offered nothing. Here is how to find which one."
date: 2026-12-29 13:46:00 +0530
tags: [woocommerce, checkout, debugging, maintenance]
cta_title: "Customers hitting a dead end at shipping?"
cta_text: "The WooCommerce Store Audit checks checkout, shipping, tax and plugin conflicts, and returns a written report with what to fix first."
cta_url: /woocommerce-audit/
cta_label: "See the Store Audit"
image:
  path: /assets/imgs/blog/og-woocommerce-no-shipping-options-available.png
  width: 1200
  height: 630
  alt: "WooCommerce No Shipping Options Available: What to Check"
---

If WooCommerce shows "no shipping options available" at checkout, the usual cause is that the customer's address matched a shipping zone that has no enabled method for that cart, or matched no useful zone at all. The message is not a general failure. It means WooCommerce ran its shipping calculation and came back with an empty list. So the fastest way to fix it is to find out which zone the failing address matched, then check what that zone is allowed to offer.

The checkout wording in current WooCommerce source is: "There are no shipping options available. Please ensure that your address has been entered correctly, or contact us if you need any help." On the cart page you may see "No shipping options were found for" followed by the address instead. Both come from the same empty result.

Shipping changes affect what real customers can buy, so work on a staging copy where you can, or change one setting at a time and note what you changed. If you only have a live store, take a backup first.

## Find the zone the address matched, not the zone you expected

WooCommerce picks one shipping zone per package. In the zone lookup code (`class-wc-shipping-zone-data-store.php`), the query matches a customer's country, state, continent and postcode against your zones, sorts the matches by zone order, and returns the first one with `LIMIT 1`. Then only the enabled methods from that single zone are loaded.

That has a consequence that catches people out: **a later zone is never used as a fallback.** If a customer matches your first zone, and that zone has no enabled method, WooCommerce does not go on to try the next zone. The cart gets no rates.

So the first job is to see the matched zone. Turn on debug mode in WooCommerce > Settings > Shipping > Shipping settings. The setting's description is "Enable shipping debug mode to show matching shipping zones and to bypass shipping rate cache." With it on, WooCommerce adds a notice reading `Customer matched zone "Your Zone Name"`. In the source that notice is skipped during checkout and AJAX requests, so look for it on the cart page after entering the failing address, and switch debug mode off again when you are done because it also bypasses the rate cache.

Now compare the zone it names with what you meant to happen. Typical mismatches:

- **A broad zone sits above a narrow one.** A "United States" zone listed above a "California" zone swallows California addresses, because order decides. Drag the narrower zone higher in WooCommerce > Settings > Shipping.
- **A zone has locations but every method is disabled or deleted.** Each method has its own on/off toggle inside the zone. A zone can look complete in the list and still have nothing enabled.
- **Postcode rules exclude the address.** The lookup code removes any zone that has postcode rules the customer's postcode does not satisfy. A typo such as a missing wildcard in a range makes a whole zone invisible to some customers and fine for others, which looks random until you compare postcodes.
- **A zone with no locations.** The matching query also accepts zones that have no location rows. I would treat an empty zone near the top of the list as suspicious and either fill it in or delete it.

If no zone matches at all, WooCommerce uses its "Locations not covered by your other zones" zone. If that one has no method either, customers outside your named regions hit the message. Adding a method there is a legitimate choice only if you actually want to ship worldwide, so decide that as a business question first.

## Check that the country is allowed to ship at all

Zones are only half of it. In WooCommerce > Settings > General there is a "Shipping location(s)" setting that limits where you ship. In `class-wc-shipping.php`, a package whose destination country is not in the allowed shipping countries is treated as not shippable, and in that case only local pickup methods are still offered.

This explains the case where a customer in a country you removed sees nothing, even though a zone covers it. The zone looks right, the setting above it overrides it. If you changed the list of countries recently, or an import or plugin changed it, check this setting early.

## Look at the rules inside the method that should have appeared

Once the zone is right, check the methods in it one by one.

**Free shipping with conditions.** The Free shipping method can require a valid coupon, a minimum order amount, either, or both. If a store offers free shipping only above a minimum and has no paid method in the same zone, a customer below the minimum gets an empty list. There is also a checkbox, "Apply minimum order rule before coupon discount". Without it, a discount coupon can drop the cart total below the minimum and make the free option disappear after the coupon is applied. The symptom is shipping disappearing right after a customer enters a code. Keep at least one paid method in the zone unless you really mean to block the order.

**Hide rates when free shipping is available.** Settings > Shipping > Shipping settings has an option to hide other rates when free shipping is available. It keeps free shipping and local pickup and removes the rest. That is intended, but if free shipping then fails for some reason elsewhere, check that this option is not hiding what you expected to see.

**Flat rate and shipping classes.** Flat rate has a cost field and a per-class cost for each shipping class, plus a "no shipping class cost" field for products without a class. A misconfigured formula can produce a wrong price, but a method returning no rate at all is rarer. If you only see the problem for carts containing certain products, compare their shipping class and weight, and test each product alone.

## Rule out a plugin that removes the rates

WooCommerce passes the final list through the `woocommerce_package_rates` filter. In the source, a filter that returns `false` or a non-array leaves the cart with an empty list, and the code comment says that is intentional so third parties can remove rates. That is how shipping plugins, delivery date plugins, courier rate plugins and custom snippets work. They are also where an expired API key, a changed courier account, or a code snippet pasted from a forum quietly turns "some rates" into "none".

To check:

1. Switch the theme to a default theme and disable every plugin that touches shipping or cart totals, on staging.
2. If shipping returns, re-enable plugins in groups until it fails again.
3. Check the plugin's own logs for the failing address, for example a rate API returning an authentication error.

The method for doing that safely is in [finding a plugin conflict without taking the live site down]({{ '/blog/woocommerce-plugin-conflict-without-downtime/' | relative_url }}).

## Stop testing with a cached or wrong address

WooCommerce stores calculated rates in the customer's session and reuses them while the package is unchanged. The code builds a hash of the package and a shipping cache version, and only recalculates when the hash changes or when debug mode is on. So if you fix a zone and test in the same browser session, you may still see the old result.

When you retest, use a private window or a different browser, and use an address that actually failed for a customer (from a support email or the order notes), not your own. Your own address may match a zone you built for yourself.

If the cart works for you but empties or logs out customers before they reach shipping, that is a different problem. The causes are in [why a WooCommerce cart keeps emptying]({{ '/blog/woocommerce-cart-keeps-emptying/' | relative_url }}). And if the shipping step works but the totals look wrong, [tax settings]({{ '/blog/woocommerce-tax-not-calculating/' | relative_url }}) are the next place to check.

Also look at the "Hide shipping costs until an address is entered" setting. It is a display choice, not an error: with it on, a cart with no address shows no rates until the customer fills one in.

## WooCommerce no shipping options available: a short order to work through

1. Reproduce with a real failing address in a private window.
2. Turn on shipping debug mode and note the matched zone on the cart page.
3. Check zone order and that the zone has at least one enabled method.
4. Check General > Shipping location(s) for the customer's country.
5. Check free shipping conditions, the coupon option and the hide-rates setting.
6. Test each product alone for class or weight problems.
7. Disable shipping and cart plugins in groups on staging.
8. Turn debug mode off and retest with a fresh session.

## Where an engineer helps

Everything above is within reach of a careful store owner. The part that usually needs an engineer is a store with many zones and classes, or where a shipping plugin or custom code filters rates, and the result depends on the product, the address and the coupon together. If you would like checkout, shipping and tax reviewed with that in mind, the [WooCommerce Store Audit]({{ '/woocommerce-audit/' | relative_url }}) covers them, along with plugin conflicts and performance, in a written report so you know what to fix first.

Sources: WooCommerce's [shipping zones documentation](https://woocommerce.com/document/setting-up-shipping-zones/), and the WooCommerce source for [class-wc-shipping.php](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/includes/class-wc-shipping.php), [class-wc-shipping-zone-data-store.php](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/includes/data-stores/class-wc-shipping-zone-data-store.php) and [class-wc-shipping-free-shipping.php](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/includes/shipping/free-shipping/class-wc-shipping-free-shipping.php). Menu labels and defaults can change between releases, so check the version you run.
