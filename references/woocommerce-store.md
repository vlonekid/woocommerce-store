# WooCommerce Store Reference

## 1. Product modeling

### Simple product

```php
$product = new WC_Product_Simple();
$product->set_name('نام محصول');
$product->set_status('publish');
$product->set_catalog_visibility('visible');
$product->set_regular_price('490000');
$product->set_sale_price('390000');
$product->set_manage_stock(true);
$product->set_stock_quantity(20);
$product->set_stock_status('instock');
$product->set_category_ids([$category_id]);
$product->set_image_id($image_id);
$product->set_sku('VP-101');
$product->save();
```

### Variable product

```php
$product = new WC_Product_Variable();
$product->set_name('نام محصول متغیر');
$product->set_status('publish');
$product->set_category_ids([$category_id]);
$product->save();

$attribute = new WC_Product_Attribute();
$attribute->set_name('pa_flavor');
$attribute->set_options($term_ids);
$attribute->set_visible(true);
$attribute->set_variation(true);
$product->set_attributes([$attribute]);
$product->save();

$variation = new WC_Product_Variation();
$variation->set_parent_id($product->get_id());
$variation->set_attributes(['pa_flavor' => 'mint']);
$variation->set_regular_price('490000');
$variation->set_manage_stock(true);
$variation->set_stock_quantity(10);
$variation->save();
```

Rules:

- Create global attributes with `wc_create_attribute()` and terms with `wp_insert_term()`.
- Use `WC_Product_Attribute`, `WC_Product_Variation`, and CRUD setters.
- Do not write directly to `wp_posts`/`wp_postmeta` for products.
- Set `product_type` correctly (`simple`, `variable`, `variation`).
- Clear transients after changes: `wc_delete_product_transients()`, `wp_cache_flush()`.
- Use `wc_get_product()` / `wc_get_products()` rather than `WP_Query` for product data.
- For sample data, use stable SKUs (`VP-101`) so import is idempotent.

## 2. Currency, prices, and Persian digits

Set the store currency to the local currency (for Iran, `IRT` if prices are in Toman). Be consistent: never mix Toman and Rial.

```php
add_filter('woocommerce_currency_symbol', function (string $symbol, string $currency): string {
    return $currency === 'IRT' ? 'تومان' : $symbol;
}, 10, 2);
```

For Persian digits, format the final price string, not stored values:

```php
function fa_digits(string $value): string {
    return strtr($value, [
        '0' => '۰', '1' => '۱', '2' => '۲', '3' => '۳', '4' => '۴',
        '5' => '۵', '6' => '۶', '7' => '۷', '8' => '۸', '9' => '۹',
    ]);
}
```

Be careful with HTML: if filtering `wc_price`, preserve tags and only replace digits in text nodes. Test cart, checkout, emails, and admin screens.

## 3. Cart

- Use the WooCommerce cart template or a safe override.
- Quantity inputs: `input[type="number"]` with `min`, `max`, `step`, and a label.
- Debounce AJAX quantity updates (e.g. 40ms–300ms); do not fire on every keystroke.
- Keep input focus after updates; update totals in place.
- Show coupon form, applied coupons, shipping estimate, and totals.
- Empty cart state with "continue shopping".
- Test single item, multiple items, sale item, out-of-stock, coupon.

## 4. Checkout

- Test with the chosen shipping destination. For digital-only or pickup stores, `woocommerce_ship_to_destination` can be `billing_only`.
- Reorder fields with `woocommerce_checkout_fields`.
- If using CSS grid, assign explicit `grid-row` values so field order stays stable across themes/plugins.
- Disable Select2 only if your native selects are fully styled and accessible.
- Test required fields, validation errors, order review updates, and order-received page.
- Use a real test order; check admin order, emails, stock reduction, notes.
- Never cache checkout or cart.

## 5. Shipping

- Create a zone for the actual country/region.
- Add methods in intended priority order. If free shipping should win when the cart qualifies, add it **before** flat rate.
- Set free-shipping threshold that matches the business rule.
- Test below threshold, at threshold, above threshold, and after a coupon changes the total.
- Set shipping destination if needed (`woocommerce_ship_to_destination` = `billing_only` for one-address checkout).

## 6. Payment and email

- For demos, enable offline methods: Cash on Delivery, cheque, bank transfer. Disable the rest.
- Do not ship a live gateway without merchant credentials, provider approval, and a test transaction.
- Document the exact gateway plugin the buyer must install (Zarinpal, Zibal, IDPay, etc.).
- Never store card data in WordPress.
- Configure SMTP; `wp_mail()` alone is unreliable. Test order emails arrive.

## 7. Reviews

WooCommerce reviews are comments with a `rating` meta value.

- Enable ratings/reviews in WooCommerce settings.
- Use `comment_form()` with the product ID or WooCommerce's review template.
- Validate rating and comment; use nonces; handle submission through WordPress/WooCommerce APIs.
- Display stars with a text alternative («۵ از ۵»).
- Test moderation, logged-in vs guest, and count/rating update after submission.
- Demo reviews must be labelled sample content.

## 8. HPOS compatibility

```php
add_action('before_woocommerce_init', function (): void {
    if (class_exists(\Automattic\WooCommerce\Utilities\FeaturesUtil::class)) {
        \Automattic\WooCommerce\Utilities\FeaturesUtil::declare_compatibility(
            'custom_order_tables',
            __FILE__,
            true
        );
    }
});
```

Test orders with HPOS enabled: `wp wc shop_order list --user=admin` or the admin UI.

## 9. Store settings reference

| Setting | Recommended demo value |
|---|---|
| Currency | Local currency code (IRT for Toman) |
| Currency position | Right or left – consistent with design |
| Thousand separator | ٬ or , |
| Decimals | 0 for Toman |
| Shipping destination | Billing only (if one address) or shipping |
| Guest checkout | Allowed or account required per business |
| Coupons | One real demo code (e.g. `VAPE10` 10%) |
| Reviews | Enabled with moderation |
| Coming Soon / Store Pages Only | Disabled so shop pages are public |
| Checkout fields | Required first name, last name, phone, address, city, postcode as needed |

## 10. Test matrix

| Area | Cases |
|---|---|
| Catalog | Shop loads, category filter, on-sale, search, pagination/load-more, empty state |
| Simple product | price, stock, add to cart, buy now |
| Variable product | variation selection, price/stock update, invalid submit blocked |
| Cart | empty, single, multiple, quantity, remove, coupon valid/invalid |
| Shipping | below/at/above threshold, coupon changes eligibility |
| Checkout | validation, shipping method, payment method, place order |
| Order | received page, admin order, stock reduced, email |
| Reviews | submit, count increments, rating shown |
| Account | orders list, order details |
| Cross-cutting | mobile 390, dark/light, RTL, cache, HPOS |

## 11. Exit gate

- [ ] Products, variations, attributes, categories exist as real objects.
- [ ] Add-to-cart works for simple and variable products.
- [ ] Cart totals, coupon, shipping match the server.
- [ ] Test order placed and verified in admin.
- [ ] Review submitted and count updated.
- [ ] Offline methods only; gateway installation documented.
- [ ] HPOS declared and tested.
- [ ] No PHP notices from the theme in `debug.log`.
- [ ] Cart/checkout excluded from cache.
