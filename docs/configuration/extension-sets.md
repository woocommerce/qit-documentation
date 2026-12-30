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

Popular WordPress.org plugins that stores run next to WooCommerce. Most are picked from the [WordPress.org popular plugins](https://wordpress.org/plugins/browse/popular/), with one plugin per category. `facebook-for-woocommerce` is not on that list. It is included because it has caused compatibility problems before.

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
- **Sets are defined by QIT.** You cannot define your own set in `qit.json`, and `qit.json` has no `extension_set` property.
- **`--plugin` and environment `plugins` do not work with a set.** The CLI stops with an error if you pass `--plugin` with `--extension_set`. Plugins listed under `plugins` in an [environment](environments.md) are not installed in a run that uses a set, and no error is shown. To test with only your own list of plugins, use them without `--extension_set`.
- **You can add plugins to a set from a `qit.json` profile.** See [Adding plugins to a set](#adding-plugins-to-a-set). These commands have no `--additional_plugins` option, so it cannot be done from the command line.
- **An unknown set name is an error.** The CLI prints the sets that are available.

## Adding plugins to a set

To install more plugins next to a set, list them under `additional_plugins` in a `qit.json` [profile](profiles.md). This works for `run:activation`, `run:woo-e2e` and `run:woo-api`.

```json
{
  "test_types": {
    "activation": {
      "default": {
        "additional_plugins": ["woocommerce-bookings", "contact-form-7"]
      }
    }
  }
}
```

Each entry is a WordPress.org plugin slug, a WooCommerce.com product slug or a WooCommerce.com product ID. Then run the test with the set:

```qitbash
qit run:activation my-extension --extension_set=popular-plugins
```

QIT installs the plugins in the set and the plugins in the profile.

## Related Topics

- [Test options](../support/test-options.md) - Which options each test type supports
- [Environments](environments.md) - Saving a list of plugins for reuse
