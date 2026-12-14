# WooCommerce Store Setup Checklist

## Store basics

- [ ] Currency code and symbol set (e.g. `IRT` / تومان)
- [ ] Decimals and thousand separator checked on prices
- [ ] Store address set for tax and receipts
- [ ] Selling locations and shipping locations set
- [ ] Guest checkout policy decided
- [ ] "Coming soon" / "Store pages only" disabled for public testing

## Catalog

- [ ] Categories created with real names
- [ ] Global attributes created (e.g. flavor, nicotine, color)
- [ ] Variable products have all variations with price, stock, SKU
- [ ] Simple products have price, stock, SKU, images
- [ ] Out-of-stock behavior set (hide vs show)
- [ ] Product images optimized
- [ ] Sample products clearly labelled demo

## Shipping

- [ ] Zone for the target country
- [ ] Free shipping added **before** flat rate if it should be the default when eligible
- [ ] Free shipping threshold set
- [ ] Flat rate cost set
- [ ] Shipping destination matches checkout design
- [ ] Threshold tested below, at, above, and with coupon

## Payments

- [ ] Offline methods enabled for demo (COD, cheque/transfer)
- [ ] Live gateways disabled until credentials and approval exist
- [ ] Gateway plugin install documented
- [ ] Test transaction done in sandbox if live gateway is configured

## Checkout and emails

- [ ] Required fields match business needs
- [ ] Field order stable on mobile and desktop
- [ ] Error messages readable
- [ ] Order received page tested
- [ ] Admin order created and correct
- [ ] Stock reduced
- [ ] Order email arrives (SMTP configured)
- [ ] Cart, checkout, account excluded from page cache

## Reviews and accounts

- [ ] Reviews enabled and moderation set
- [ ] Test review submitted with rating
- [ ] Account orders and addresses pages work

## Order storage

- [ ] HPOS compatibility declared
- [ ] Order tested with HPOS enabled
- [ ] No direct `wp_postmeta` order queries in custom code
