---
title: "WooCommerce Purchases Missing in GA4: How to Find the Cause"
description: "WooCommerce purchases missing in GA4, or counted twice? Match orders to GA4 by transaction ID, then check redirects, consent and double tags."
read_time: "8 min read"
excerpt_text: "When GA4 and WooCommerce disagree, the totals will not tell you why. Matching orders to GA4 purchases one by one will. Here is the method, and the usual places the gap comes from."
date: 2026-12-15 13:47:00 +0530
tags: [woocommerce, checkout, debugging, wordpress]
cta_title: "Want your orders matched against GA4, order by order?"
cta_text: "The free GA4 tracking audit compares your WooCommerce orders with GA4 purchases by transaction ID and explains the likely cause of each gap."
cta_url: /woocommerce-ga4-audit/
cta_label: "Request the free GA4 audit"
image:
  path: /assets/imgs/blog/og-woocommerce-purchases-missing-in-ga4.png
  width: 1200
  height: 630
  alt: "WooCommerce Purchases Missing in GA4: How to Find the Cause"
---

If WooCommerce purchases are missing in GA4, or GA4 shows more purchases than the store took, stop comparing totals. Export the orders for one week, export the GA4 purchase events for the same week with their transaction IDs, and match them one by one. The list of orders GA4 never saw, and the list of IDs it saw twice, will point at the cause far faster than a revenue gap will.

Some difference is normal. GA4 only records visitors whose browser runs the tag and is allowed to send it. WooCommerce records every order it creates. The question is whether the gap is small and steady or large, lopsided and new.

## Find WooCommerce purchases missing in GA4 by transaction ID

A percentage difference tells you that something is wrong and nothing about where. Order-level matching tells you which orders are affected, and the pattern in that list is the diagnosis.

1. In WooCommerce, export orders for a fixed period. Keep the order number, status, payment method, date, device if you capture it, and total.
2. In GA4, open Explore and build a free-form table with the dimension Transaction ID and the metric Event count, filtered to the `purchase` event, for the same period. Export it.
3. Put both lists side by side. Orders with no GA4 row are missing purchases. GA4 rows with a count above one are duplicates.
4. Sort the missing orders by payment method, order status, and whether the customer was logged in. One of those will usually cluster.

Match on what the tag actually sends. GA4 deduplicates on the `transaction_id` parameter, so the value in GA4 may be the order number, not the internal order ID. The Google Analytics for WooCommerce plugin sends the order number by default, and runs it through a filter so sequential order number plugins are respected. If you use a custom order number plugin, compare against that number, or every order will look missing.

Check the time zone of both exports as well. An order placed at 11:30 pm store time can land on the next day in a GA4 property set to another time zone, and that alone makes a daily comparison look worse than it is.

## Why the thank-you page is where purchases go missing

Most WooCommerce tracking setups fire the `purchase` event on the order received page, the page a customer sees after paying. WooCommerce runs the `woocommerce_thankyou` action there, and tracking plugins hook into it. That design has three weak points.

**The customer never gets back to the page.** With gateways that take the buyer to a hosted payment page, the order is created and paid, but the buyer closes the tab before the redirect returns. WooCommerce still has the order, and GA4 never gets the event. If your missing orders cluster on one redirect-style payment method, this is the first suspect. It is also not an error you can see: the store works, the money arrives, and the report is short.

**The page loads but the event does not fire.** A cache that serves a stored copy of the order received page, a script optimizer that delays or removes the tag, or a theme with a customized thank-you template that drops the hook can all do this. Place a test order and watch the browser's network tab for a request to Google's collect endpoint on that page. If you do not see one, fix that before anything else.

**The page loads twice.** Customers refresh, bookmark the link, or open it again from the order email. Without protection, each load can send another `purchase` event. GA4 helps here: Google documents that purchases sharing a transaction ID are deduplicated, and that an empty `transaction_id` is a problem because all such events collapse into one. That plugin goes further and marks the order with a `_ga_tracked` flag after the first send, so a reload does not repeat it. Other plugins and hand-written snippets may not.

One more detail from the WooCommerce template: the `woocommerce_thankyou` action runs on that page even when the order has the failed status, and the page shows a failed-payment notice instead of the order summary. Whether a given tracking setup records a `purchase` for a failed order depends on whether it checks the status. The Google Analytics for WooCommerce plugin skips failed and cancelled orders. A custom snippet that only reads the order ID might not. If GA4 holds transaction IDs that WooCommerce shows as failed or cancelled, check that.

## Duplicate purchases usually mean two tags, not one bad one

When the same transaction ID appears with a count of two or more, look at how many things on the site are able to send ecommerce events.

- A tracking plugin and a Google Tag Manager container that both send `purchase`.
- A theme or page builder with its own Google tag pasted into a header field.
- The Google Analytics for WooCommerce plugin plus an older snippet someone added during a previous agency project.

The plugin's own readme says it directly: duplicate Google Analytics code causes a conflict in tracking, and other Analytics plugins and code should be removed. In the browser, the GA4 DebugView, or the Tag Assistant preview for a GTM container, will show how many `purchase` events one test order produced and which tag sent each.

Duplicates that carry different transaction IDs are a separate problem. If one tag sends the order number and another sends the internal post ID for the same order, GA4 cannot deduplicate them, because it sees two different transactions. You will find them as pairs: two rows, similar totals, different IDs, near the same time.

## Consent banners and blockers explain a steady gap, not a sudden one

Some visitors decline analytics cookies, and some browsers or extensions block the Google tag. Neither one produces an error on your side. This is a real reason GA4 can show fewer purchases than the store, and it is a reason a gap exists at all.

Where the consent banner is concerned, the thing worth checking is order of events. Google's consent guidance says the default consent state must be set on every page before any command that sends measurement data. If a banner loads late and the tag fires first, or the update after the visitor accepts never reaches the tag, purchases from accepting visitors can go unrecorded. For banners that load asynchronously, Google documents a `wait_for_update` setting for exactly this reason. Test with a clean browser profile: decline, accept, and place an order each way.

A consent-related gap tends to be steady. If the gap appeared overnight, look at what changed on that date: a plugin or theme update, a new payment method, a new banner, a tag manager publish. A before-and-after comparison of the order-level match, split at the change date, usually settles it.

## A checklist in order of how fast each check is

1. Place a test order with each payment method, from a clean browser, and watch for one `purchase` event with the right ID and value.
2. Check that the order received page is not cached for visitors and that your optimizer is not delaying the tag.
3. Count how many tools send ecommerce events: plugins, GTM containers, hardcoded snippets.
4. Confirm every `purchase` carries a non-empty `transaction_id` that matches the order number you will compare against.
5. Run the order-level match for one recent week and sort the missing orders by payment method and status.
6. Confirm the consent default is set before the tag fires, and test accept and decline.
7. Compare revenue only after the counts match. Differences in tax, shipping, currency and refund handling are a separate layer: GA4 expects refunds to be sent as a `refund` event that carries the original transaction ID.

Do not start by changing the tracking plugin. Replacing the tool before you know which orders are missing can hide the cause and, if two tools end up running together for a while, create fresh duplicates.

## What to take care with on a live store

Test orders create real orders, so use a payment method or a gateway test mode that will not charge a card, and cancel or delete the test orders afterwards so they do not distort reports. Take a backup before editing the theme, a snippet plugin or the tag container, and prefer a staging copy for template changes. Be careful publishing a GTM container change late on a busy sales day. It is a live change to what every visitor's browser runs.

The method here finds where the gap comes from. It cannot tell you what revenue the ad platforms lost because of it, and I would not put a number on that without your own order data.

If you would rather hand the matching to someone who does it for a living, the [free GA4 tracking audit]({{ '/woocommerce-ga4-audit/' | relative_url }}) reconciles your orders against GA4 and returns a written list of missing and duplicated transactions with the likely cause of each. If the gap sits next to slow or failing checkouts, the [WooCommerce Store Audit]({{ '/woocommerce-audit/' | relative_url }}) covers the checkout and payment gateway side, and the guide to [orders stuck on pending payment or on hold]({{ '/blog/woocommerce-orders-stuck-pending-payment-on-hold/' | relative_url }}) explains why some orders never reach the status your tracking expects.

Sources: [transaction ID deduplication in Google Analytics Help](https://support.google.com/analytics/answer/12313109), [GA4 ecommerce purchase and refund events](https://developers.google.com/analytics/devguides/collection/ga4/ecommerce?client_type=gtm), [Google tag consent mode](https://developers.google.com/tag-platform/security/guides/consent), the [WooCommerce order received template](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/templates/checkout/thankyou.php), and the [Google Analytics for WooCommerce source](https://github.com/woocommerce/woocommerce-google-analytics-integration/blob/trunk/includes/class-wc-abstract-google-analytics-js.php). Google's documentation and plugin versions change, so recheck the details against your own setup before changing anything.
