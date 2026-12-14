---
name: "WooCommerce Store"
description: "Integrate a real WooCommerce store into a WordPress theme: model simple and variable products with attributes and variations, configure currency, cart, coupon, shipping, tax, checkout fields, payment methods, reviews, HPOS-compatible orders, and test the complete purchase flow. Use when building or fixing an online store."
license: MIT
compatibility: OpenCode, Claude Code, Codex, Cursor
metadata:
  version: "1.0.0"
  skill: "woocommerce-store"
  part: "05/13 — Website Builder Skills"
  tags: "woocommerce, wordpress, ecommerce, products, variations, checkout, shipping, payments, hpos"
---

# WooCommerce Store

Build a store with real WooCommerce objects and a purchase flow a customer can actually complete. Templates are the easy part; products, variations, cart, shipping, checkout, and test orders are the real work.

## When to use this skill

- Turning a catalog design into real products, variations, and categories.
- Building or overriding cart, checkout, product, and review templates.
- Configuring currency, coupons, shipping zones, tax, and payment methods.
- Fixing a store where add-to-cart, totals, coupons, or checkout do not work.
- Preparing a WooCommerce theme for delivery or a fresh install.

Pair with `wordpress-classic-theme` for theme structure and `wp-demo-importer` for seeding demo data.

## Non-negotiables

1. **Use WooCommerce CRUD APIs** (`WC_Product_Simple`, `WC_Product_Variable`, `WC_Product_Variation`, `wc_get_product()`, `wc_get_orders()`), never raw SQL or direct postmeta writes for products/orders.
2. **Do not hardcode product cards in PHP.** Render from WooCommerce objects so price, stock, sale, ratings, and variations stay correct.
3. **No fake payments.** Demos use offline methods (COD, cheque, bank transfer). A live gateway needs provider credentials, sandbox tests, and merchant approval.
4. **No invented reviews.** Demo reviews are labelled sample content.
5. **Test with a real order.** A store is not working until checkout, order-received, admin order, stock reduction, and email all work in test mode.
6. **Declare HPOS compatibility** and test orders with custom order tables enabled.

## Workflow

### 1. Model the catalog

Decide product types (simple, variable, grouped, external), global attributes (`pa_flavor`, `pa_nicotine`) vs custom attributes, variation matrix, categories, SKUs, stock, images, and pricing (regular/sale). Read `references/woocommerce-store.md`.

### 2. Model the store settings

- Currency code, symbol, decimals, thousand separator, Persian digit display.
- Shipping zone(s), methods, priority order, free-shipping threshold, local pickup.
- Tax inclusive/exclusive, rates, display.
- Coupons: code, type, amount, restrictions, usage limits, expiry.
- Payment methods: offline for demo; document the gateway plugin for production.
- Checkout fields and shipping destination.
- Reviews enabled; moderation policy.

### 3. Build the storefront templates

- `archive-product.php` for shop/category; `single-product.php` for product pages.
- Override only the WooCommerce templates you need under `woocommerce/`.
- Product cards: image, badges, title, price, rating, stock, add-to-cart, wishlist.
- Variable product: attribute pills/selects with accessible names; price/stock/image updates on variation change; submit enabled only for a valid variation.
- Cart: quantity stepper with debounced AJAX updates, remove, coupon, totals.
- Checkout: native selects if you dequeue Select2; explicit grid rows if using CSS grid; test validation.
- Reviews: real comment form with rating, nonce, moderation.

### 4. Wire interactions

- Add-to-cart for simple and variable products; buy-now if required.
- Cart updates without losing input focus; announce totals via `aria-live`.
- Empty-cart state with a continue-shopping link.
- Coupon apply/remove and clear error messages.
- Mini-cart or cart count refreshed from the server.
- Checkout order review updates when shipping/payment changes.

### 5. Test end-to-end

Cover: empty cart, add simple, add variable, quantity change, remove, coupon valid/invalid, shipping below/at/above threshold, checkout validation, place order, order received, admin order, stock reduction, review submit, account orders, 404, mobile 390px, light/dark themes, RTL.

### 6. Harden and document

- Dequeue Select2 only if your native selects are fully accessible/styled.
- Exclude cart/checkout/account from page cache.
- Document gateway install, SMTP, shipping/tax setup, and demo content replacement.
- Keep demo data replaceable and label it clearly.

## Templates and references

| File | Use |
|---|---|
| `references/woocommerce-store.md` | Product modeling code, currency/digits, cart, checkout, shipping, payment, reviews, HPOS, test matrix |
| `templates/store-setup-checklist.md` | Settings checklist for a new store |

## Output contract

Report: product counts by type, variations, categories, attributes, coupons, shipping zone/methods/threshold, currency, payment methods, test order number/status, and any untested configuration. Do not call checkout "working" without a placed order and a verified admin record.
