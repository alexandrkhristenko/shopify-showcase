# Shopify showcase

Shopify apps by [Oleksandr Khrystenko](https://khrystenko.dev). Each app has its own public repository with tests, CI and setup steps.

## Volume Pricing

[![CI](https://github.com/alexandrkhristenko/shopify-volume-pricing/actions/workflows/ci.yml/badge.svg)](https://github.com/alexandrkhristenko/shopify-volume-pricing/actions/workflows/ci.yml)

Quantity discounts: buy more of one product, pay less for each unit. The product page, the cart and the checkout show the same price. The app needs no server.

[![Product page where the active tier and the unit price change with the quantity](https://raw.githubusercontent.com/alexandrkhristenko/shopify-volume-pricing/main/docs/images/storefront.gif)](https://github.com/alexandrkhristenko/shopify-volume-pricing)

- **Shopify parts:** Discount Function, two admin UI extensions, theme app extension
- **Languages:** Rust, JavaScript with Preact, Liquid
- **Worth a look:** tests that hold the function within the platform limits on carts with 200 and 500 lines

**[Code and setup](https://github.com/alexandrkhristenko/shopify-volume-pricing)**

## Planned

- **Checkout rules:** cart validation, delivery and payment customization, checkout UI
- **Bulk sync:** large data imports through the Admin API

The [glossary](GLOSSARY.md) defines the terms that these repositories use.
