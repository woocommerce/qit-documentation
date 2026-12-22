---
description: "Guide to extension sets: predefined collections of plugins that QIT installs next to your extension in a managed test. Available sets are compatibility (popular WooCommerce extensions) and popular-plugins (popular WordPress.org plugins). Used with the --extension_set CLI flag on run:activation, run:woo-e2e and run:woo-api. Tests with an extension set run on QIT servers."
---

# Extension Sets

An extension set is a predefined list of plugins that QIT installs and activates next to your extension during a managed test. Use one to check that your extension works alongside the plugins stores commonly run.

## Available sets

### `compatibility`

Popular WooCommerce extensions. The WooCommerce Marketplace uses this set for the [canonical compatibility check](../managed-tests/activation.md#canonical-compatibility-check-in-the-woocommerce-marketplace).

| Source | Plugins |
| -- | -- |
| WooCommerce.com | `woocommerce-gift-cards`, `woocommerce-product-addons`, `woocommerce-min-max-quantities`, `woocommerce-product-bundles`, `woocommerce-product-recommendations`, `woocommerce-payments`, `automatewoo`, `woocommerce-shipping`, `woocommerce-subscriptions`, `woocommerce-composite-products`, `woocommerce-services`, `woocommerce-bookings`, `woocommerce-shipment-tracking` |
| WordPress.org | `woocommerce-google-analytics-integration`, `mailpoet`, `jetpack` |

### `popular-plugins`

Popular WordPress.org plugins that stores run next to WooCommerce. The list is curated from the [WordPress.org popular plugins](https://wordpress.org/plugins/browse/popular/), with one plugin per category.

| Source | Plugins |
| -- | -- |
| WordPress.org | `elementor`, `wordpress-seo`, `wpforms-lite`, `advanced-custom-fields`, `google-site-kit`, `facebook-for-woocommerce` |

QIT installs and activates these plugins with their default settings. It does not configure them, so a problem that needs a configured plugin, such as a page built with Elementor, is not caught by the set alone.

## Using an extension set

Pass `--extension_set` to a managed test:

```qitbash
qit run:activation my-extension --extension_set=popular-plugins
```

Extension sets are supported by:

- [`run:activation`](../managed-tests/activation.md)
- [`run:woo-e2e`](../managed-tests/woo-e2e.md)
- [`run:woo-api`](../managed-tests/woo-api.md)

The sets your CLI can use are listed next to the option in the command's help:

```qitbash
qit run:activation --help
```

## Things to know

- **Tests with an extension set run on QIT servers**, not in a local environment. Options that only apply to local runs cannot be combined with `--extension_set`, and the CLI stops with an error that names them.
- **Sets are defined by QIT.** You cannot define your own set in `qit.json`, and `qit.json` has no `extension_set` property. To test with your own list of plugins, pass each one with `--plugin`, or list them under `plugins` in an [environment](environments.md).
- **An unknown set name is an error.** The CLI prints the sets that are available.

## Related Topics

- [Test options](../support/test-options.md) - Which options each test type supports
- [Environments](environments.md) - Saving a list of plugins for reuse
