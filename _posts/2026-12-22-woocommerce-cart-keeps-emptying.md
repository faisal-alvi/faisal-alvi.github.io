---
title: "WooCommerce Cart Keeps Emptying: Causes and How to Fix It"
description: "WooCommerce cart keeps emptying or customers get logged out before checkout? The session cookie, cache rules and domain mismatches to check, in order."
read_time: "8 min read"
excerpt_text: "When a WooCommerce cart empties or a customer is logged out mid-purchase, the cause is almost always the session cookie or a cache sitting in front of it. Here is the order to check them in."
date: 2026-12-22 13:52:10 +0530
tags: [woocommerce, checkout, debugging, maintenance]
cta_title: "Carts vanishing and you cannot see why?"
cta_text: "The WooCommerce Store Audit checks checkout, caching and plugin conflicts, and returns a written report with what to fix first."
cta_url: /woocommerce-audit/
cta_label: "See the Store Audit"
image:
  path: /assets/imgs/blog/og-woocommerce-cart-keeps-emptying.png
  width: 1200
  height: 630
  alt: "WooCommerce Cart Keeps Emptying: Causes and How to Fix It"
---

When a WooCommerce cart keeps emptying, or customers get logged out between the cart and the checkout, the cause is usually the same: the browser stopped sending the WooCommerce session cookie, or a cache served a stored page instead of letting WooCommerce see the visitor. Check the cookie first, then the cache rules, then the cookie domain, then whatever changed recently. That order finds most cases without touching the live store.

This is a frustrating problem to report and to debug. The customer says "my items disappeared". Nothing is logged, no error appears, and it often works fine for you. The reason is that guest carts live in a session tied to one cookie, so anything that breaks that link makes the cart look empty without anything being "broken".

## How WooCommerce remembers a cart

Knowing the mechanism makes every check below obvious. WooCommerce core, in its session handler, works like this:

- When a guest adds something to the cart, WooCommerce sets a cookie named `wp_woocommerce_session_` followed by a hash for your site. It holds a customer ID, not the cart.
- The cart itself is stored server side, in the database, keyed by that ID. If the cookie does not come back on the next request, WooCommerce has no way to find the cart.
- A guest session lasts two days by default. A logged-in customer's session lasts seven days. Both are filterable, and capped at 30 days.
- Logged-in customers also get a persistent cart saved in their user meta, which is why a logged-in customer often keeps a cart that a guest would lose.

WooCommerce also sets `woocommerce_items_in_cart` and `woocommerce_cart_hash` cookies when the cart has items. Its caching documentation lists all of these as cookies to leave out of cache rules.

## Why the WooCommerce cart keeps emptying: check the session cookie first

Do this in a private browser window, on the same device where the problem shows up.

1. Open the shop and add a product to the cart.
2. Open the browser developer tools and find the cookies list (Application tab in Chrome, Storage tab in Firefox).
3. Confirm a cookie starting with `wp_woocommerce_session_` exists for your domain.
4. Go to the cart, then the checkout. Confirm the cookie value stays the same.

What you see decides the next step:

- **No session cookie at all after adding to cart.** Something is stopping WooCommerce from setting it, or a cache is stripping it. Go to the cache and plugin sections below.
- **Cookie exists but its value changes on every page.** A new session is being created on each request, so the old cart is orphaned. This points at a cache or CDN mixing responses, or at two different domains.
- **Cookie stays stable and the cart still empties.** The session exists but its stored data is being lost or cleared. This is rarer and points at a plugin or database problem.

## Cache rules that break carts

A page cache that serves the cart or checkout from storage shows every visitor someone else's version of the page, or an empty one. WooCommerce knows this. On the cart, checkout and My Account pages it sends no-cache headers and defines the constants that most caching plugins respect. WooCommerce's own caching guide still tells you to exclude those three pages explicitly, because a host or CDN layer may ignore the signal.

Check these in order:

1. **Cart, Checkout and My Account are excluded** in your caching plugin, your host's cache and your CDN. Three layers can each have their own list.
2. **The three WooCommerce cookies are excluded from caching** where your system supports cookie rules: `wp_woocommerce_session_`, `woocommerce_cart_hash` and `woocommerce_items_in_cart`.
3. **Requests with `?add-to-cart=` bypass the cache.** The WooCommerce guidance for Varnish passes these through.
4. **Database caching is not storing sessions.** The same guide suggests excluding `_wc_session_` if your cache layer offers database caching.

I would test cache layers one at a time on a staging copy. Turning off every cache at once on the live site proves nothing about which layer is at fault, and it can slow the store down at the worst moment. Hosts also differ in what they cache by default, so ask your host which cache sits in front of PHP, not only which plugin you installed.

## Domain, HTTPS and cookie mismatches

The session cookie is set for a specific domain and path. If a visitor moves between `example.com` and `www.example.com`, or between an HTTP and an HTTPS address, the browser may not send the cookie back, and the cart looks gone.

Look for:

- A site address in **Settings > General** that differs from how customers actually arrive. Redirects from the other version should be permanent and in place for every URL, including the cart and checkout.
- A checkout or payment step on a different domain or subdomain than the cart, such as a hosted payment page or a headless front end.
- Mixed HTTP and HTTPS. WooCommerce marks the session cookie secure when the site is on HTTPS, so a leftover HTTP link can start a second session.

## Customers logged out before checkout

Logged-out customers and empty carts share causes, but a few are specific.

- **Changed security keys.** WordPress logs everyone out when the authentication keys and salts in `wp-config.php` change. WooCommerce's session handler also treats a session cookie it cannot verify as invalid, expires it and starts over. Rotating the keys is a normal step after a security incident, so a wave of "my cart disappeared" tickets right after a cleanup is expected. Do it in a quiet period and tell staff.
- **A cache serving logged-in pages to the wrong person, or logged-out pages to a customer.** This is the same cache problem as above, shown on My Account and checkout.
- **Session expiry.** A guest who leaves a tab open for more than two days will find an empty cart by design. That is not a fault, but you can lengthen it with the `wc_session_expiration` filter if abandoned-cart recovery matters to you. WooCommerce caps it at 30 days.

## Plugins that touch cookies and sessions

Anything that can interfere with cookies, caching or sessions is a suspect:

- Cookie consent tools that block cookies until consent is given. WooCommerce exposes a `woocommerce_set_cookie_enabled` filter that lets code stop it setting cookies, so check what is hooked there. A visitor who has not accepted anything may never get a session.
- Security and firewall plugins that rewrite or strip headers.
- Plugins that clear sessions or filter restored session data. A `woocommerce_restored_session_data` filter that returns an empty array destroys the session.
- Performance plugins that delay or defer JavaScript. I would rule these out in the same test, because a cart that only looks wrong on screen is a different problem from a session that is really lost.

To find the guilty plugin without touching the live store, follow the method in [finding a plugin conflict without downtime]({{ '/blog/woocommerce-plugin-conflict-without-downtime/' | relative_url }}), and make a backup first. If the problem only began after an update, the [safe update workflow on staging]({{ '/blog/update-woocommerce-plugins-safely-staging/' | relative_url }}) is how to compare the before and after.

## What to say to the customer

While you investigate, the quickest honest fix for a customer is to retry in a private window and to log in before adding items, since a logged-in customer's persistent cart survives better than a guest's. Do not ask them to clear all their cookies. That removes the session cookie you are trying to observe.

Also record when it happens. Does it affect mobile only, one browser, one country, one payment path? A pattern points to a cause: a single browser suggests a cookie rule, a single payment method suggests a redirect to another domain. If orders are also getting stuck after payment, read [why WooCommerce orders stick on pending payment]({{ '/blog/woocommerce-orders-stuck-pending-payment-on-hold/' | relative_url }}), since the two can share a cause.

## Where an engineer helps

The checks above are things a careful store owner can do. The part that usually needs an engineer is reproducing the problem across the cache layers, the CDN and the plugins at once, and reading the response headers to see where the cookie disappears. If you would like checkout and caching reviewed with that in mind, the [WooCommerce Store Audit]({{ '/woocommerce-audit/' | relative_url }}) covers checkout, plugin conflicts and performance in a written report, so you know what to fix first.

Sources: [WooCommerce: configuring caching plugins](https://github.com/woocommerce/woocommerce/blob/trunk/docs/best-practices/performance/configuring-caching-plugins.md) and the WooCommerce [session handler source](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/includes/class-wc-session-handler.php). Defaults can change between releases, so check the version you run before changing production settings.
