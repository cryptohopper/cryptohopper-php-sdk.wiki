# Cryptohopper PHP SDK — Wiki

Welcome. The PHP SDK's deep-dive documentation hasn't been migrated into wiki form yet — for now, the README is the canonical source. Substantial wiki pages (Getting Started / Authentication / Error Handling / Rate Limits, matching the other SDKs) are on the roadmap.

## Where to find things today

- [README](https://github.com/cryptohopper/cryptohopper-php-sdk/blob/main/README.md) — install, quickstart, every resource and method
- [CHANGELOG](https://github.com/cryptohopper/cryptohopper-php-sdk/blob/main/CHANGELOG.md) — what changed per release
- [Package on Packagist](https://packagist.org/packages/cryptohopper/sdk)
- [Source code](https://github.com/cryptohopper/cryptohopper-php-sdk)
- [Public API docs](https://docs.cryptohopper.com)
- [Shared SDK versioning policy](https://github.com/cryptohopper/cryptohopper-resources/blob/main/VERSIONING.md)
- [Overview of all official SDKs](https://github.com/cryptohopper/cryptohopper-resources/blob/main/docs/sdks.md)

## Sibling SDKs with deeper docs

The Node, Python, Go, Ruby, and Rust SDK wikis have already been written. The shape and patterns translate cleanly to PHP — the wiki content is a faithful port (PSR-7 client semantics, `composer` install, exception-based error handling).

In the meantime, the [Node SDK wiki](https://github.com/cryptohopper/cryptohopper-node-sdk/wiki) is the best parallel reference for understanding the SDK's overall design (error taxonomy, retry model, rate-limit handling, etc.).
