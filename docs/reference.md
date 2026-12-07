# ConnectReseller integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `connectreseller`
- Class: `Modules\DomainProviders\ConnectReseller\ConnectResellerRegistrar`
- Installed path: `modules/domain_providers/connectreseller/ConnectResellerRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy
- `dns` — manage DNS records
- `pricing` — import TLD pricing

## Settings

- `api_key` (password), required — API Key. ConnectReseller panel → Settings → API. Whitelist this server's IP address there too.
- `reseller_id` (text) — Reseller ID. Optional. Used by Test Connection to show your available funds.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
