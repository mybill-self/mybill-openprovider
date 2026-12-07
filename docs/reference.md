# Openprovider integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `openprovider`
- Class: `Modules\DomainProviders\Openprovider\OpenproviderRegistrar`
- Installed path: `modules/domain_providers/openprovider/OpenproviderRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy

## Settings

- `username` (text), required — Username. Your Openprovider control panel login. Create a separate API user under Account → Users if you can.
- `password` (password), required — Password. Allow this billing server's IP under Account → API settings. Test mode uses the Openprovider sandbox account.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
