# Openprovider for MyBill

Dutch wholesale registrar with 1,500+ TLDs. Register, transfer, renew, nameservers, transfer lock, auth code and WHOIS privacy.

This is the official Openprovider domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Openprovider website: https://www.openprovider.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Openprovider** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Openprovider credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Username | text | Yes |
| Password | password | Yes |

- **Username** — Your Openprovider control panel login. Create a separate API user under Account → Users if you can.
- **Password** — Allow this billing server's IP under Account → API settings. Test mode uses the Openprovider sandbox account.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-openprovider/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
