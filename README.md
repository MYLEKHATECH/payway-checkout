# PayWay Checkout SDKs

Clients for the **ABA PayWay Ecommerce Checkout** API in several languages.
For the PayWay *partner* API (merchant onboarding), see
[payway-partner](https://github.com/MYLEKHATECH/payway-partner).

| Language | Package | Version | Source |
|---|---|---|---|
| PHP | `kechankrisna/php_payway` | 2.0.0 | [`php/`](php/README.md) in this repository |
| Node.js | [`@kechankrisna/payway-checkout`](https://www.npmjs.com/package/@kechankrisna/payway-checkout) (npm) | 2.0.0 | published package |
| Dart | [`dart_payway`](https://pub.dev/packages/dart_payway) (pub.dev) | 2.0.0 | published package |
| Flutter | [`flutter_payway`](https://pub.dev/packages/flutter_payway) (pub.dev) | 2.0.0: payment method widgets, built on `dart_payway` | published package |
| Kotlin (JVM) | [`io.github.kechankrisna:payway-checkout`](https://central.sonatype.com/artifact/io.github.kechankrisna/payway-checkout) (Maven Central) | 2.0.0 | published package |

This repository holds the PHP SDK only.

## Install the PHP SDK

Composer needs this repository's address first:

```bash
composer config repositories.payway vcs https://github.com/MYLEKHATECH/payway-checkout
composer require kechankrisna/php_payway
```

## Where to run it

Call PayWay from **your server**: the API key is a secret, and PayWay only
accepts requests from whitelisted domains or IPs.

## Repository layout

```
composer.json   the PHP package (it must be at the root)
php/            PHP SDK source, README and changelog
```
