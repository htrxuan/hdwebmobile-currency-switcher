=== HDWebmobile Currency Switcher ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: currency switcher, multi currency, exchange rate, currency converter, international
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers browse and check out in their own currency, with exchange rates you set in the admin that a visitor can never change through a URL.

== Description ==

HDWebmobile Currency Switcher adds a simple currency dropdown to your store. Customers pick a currency, prices convert everywhere (shop, product page, cart, checkout) using the rate you set, and their order is recorded in that currency.

= Key Features =
* Add as many currencies as you like, each with its own symbol, exchange rate, and decimal places
* A simple `[hdcs_switcher]` shortcode, plus automatic placement on shop and product pages
* Optionally show the switcher right in your site navigation menu (works with both classic and block themes)
* Optionally pick a visitor's starting currency from their country, using WooCommerce's own local geolocation -- no third-party API is called, and a visitor who picks a currency always keeps their choice
* Prices convert consistently across shop, cart, and checkout using WooCommerce's own price pipeline
* Orders are stamped with the currency the customer actually saw and paid in

= Technical & Security Highlights =
* **Settings protected.** Currencies and exchange rates can only be changed by shop managers through the settings form.
* **Visitors choose, never configure.** The shopper's switch only picks one of your configured currencies. Unknown codes are ignored.
* **Every rate validated.** Currency codes and rates are checked on save.
* **Block and classic Checkout.** Prices are converted at the store-currency level, which the block-based and the classic Cart and Checkout both use, and the order is saved in the chosen currency.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Exchange rates are set manually by the store admin -- there is no automatic exchange-rate lookup or daily update
* This does not manage multi-currency payment gateway settlement; whether your payment processor can actually settle in a given currency is between you and your gateway
* Automatic currency-by-country relies on WooCommerce's own geolocation database being set up (a free MaxMind license key under WooCommerce > Settings > Integration). If it isn't, or the visitor's country can't be determined, the store's base currency is used
* Automatic selection only chooses the *starting* currency on a visitor's first look; it never overrides a currency the visitor has picked

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-currency-switcher/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-currency-switcher/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-currency-switcher` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Under WooCommerce > HDWebmobile > Currency Switcher, add the currencies you want to offer and their rates.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Prices are converted at the store-currency level, which the block-based and the classic Cart and Checkout both use, and the order is saved in the chosen currency.

= Will it work with my theme? =
The switcher appears above the shop and product pages, through a shortcode, or in your navigation menu, on classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Add currencies =
On the Currency Switcher settings tab, add a currency code, symbol, and rate relative to your store's base currency.

= 2. Customers switch =
The switcher dropdown appears automatically on shop and product pages, and via the `[hdcs_switcher]` shortcode anywhere else. Tick "Show the currency switcher in the site navigation menu" to also add it to your header menu.

= 3. (Optional) Start from the visitor's country =
Fill in the Countries column for each currency (e.g. `US, CA` for USD) and tick "Pick a starting currency from the visitor's country". On a visitor's first look, WooCommerce's own geolocation chooses which currency to show; once they pick one themselves, that choice is remembered and always wins.

== Screenshots ==

1. The Currency Switcher settings tab under WooCommerce > HDWebmobile.
2. The currency dropdown on a shop page.

== Changelog ==

= 1.1.0 =
* New: option to show the currency switcher in the site navigation menu (classic and block themes).
* New: option to pick a visitor's starting currency from their country via WooCommerce's own local geolocation (no third-party API). Each currency takes an optional list of country codes; a manually chosen currency always wins.

= 1.0.0 =
* Initial release: capability- and nonce-gated currency configuration, cookie-based customer switch, full price-pipeline conversion.
