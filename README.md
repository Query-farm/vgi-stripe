<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Stripe Payments, Billing, Payouts and Events in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-stripe/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-stripe/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-stripe/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-stripe?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/stripe/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-stripe</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Stripe as SQL, read-only, through the [Stripe REST API](https://docs.stripe.com/api):
charges and PaymentIntents, refunds and disputes, the balance ledger and payouts,
customers and their cards, invoices and subscriptions, the product catalog, Connect,
and the event feed. Amounts come both as Stripe's minor-unit integers and as exact
decimals in the currency's major unit.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/stripe/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'stripe' AS stripe (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-stripe'
);

-- The charges() result columns (binds only; create a stripe secret and drop
-- LIMIT 0 for rows)
SELECT id, amount, amount_decimal, currency, status, created
FROM stripe.main.charges()
LIMIT 0;

-- The balance_transactions() result columns (binds only; create a stripe
-- secret and drop LIMIT 0 for rows)
SELECT id, type, amount, fee, net, available_on
FROM stripe.main.balance_transactions()
LIMIT 0;

-- Your account's country and default currency from the raw account object
SELECT body->>'$.country' AS country,
  body->>'$.default_currency' AS currency
FROM stripe.api.get('/v1/account');
```

## Documentation

- **[Orchard: Query Stripe Payments, Billing, Payouts and Events](https://query.farm/products/orchard/connectors/stripe/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/stripe/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (money, pushdown/search translation, retries, planning, generated layer)
make test-sql                  # test/sql/*.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
