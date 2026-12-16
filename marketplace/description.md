Accept card payments in WHMCS through your **Revolut Business** merchant account. Customers pay on your invoice page using Revolut's secure card field, and saved payment methods let WHMCS charge renewals automatically. WHMCS keeps control of invoices, due dates, retries and recurring billing.

Free and open source (MIT licence), developed and maintained by Cloudtria Limited.

## Features

- **Secure on-invoice card payments.** The card form is Revolut's hosted card field, embedded with WHMCS Remote Input. Card numbers and CVVs go straight to Revolut and are never stored in or passed through WHMCS.
- **Automatic recurring billing.** Cards are saved with Revolut for merchant-initiated charges, so WHMCS can capture renewal invoices on schedule. Recurring billing stays in WHMCS, with no Revolut subscription plans to manage.
- **Revolut Pay, Apple Pay and Google Pay (optional).** Offer Revolut Pay, with the method saved for future renewals, plus Apple Pay or Google Pay on supported devices.
- **Customer-managed payment methods.** Clients can add or replace a saved card or Revolut Pay method under Account → Payment Methods, verified with a zero-amount authorisation, with no charge.
- **Full and partial refunds** from the WHMCS admin area, with safe retries.
- **Refunds and chargebacks made outside WHMCS are recorded.** Refunds issued in the Revolut dashboard or app are recorded against the invoice. Chargebacks are logged on the client and, if lost, recorded as a refund.
- **Signed webhooks.** Every webhook's signature is verified, and replays are ignored, so payments are never recorded twice.
- **Transaction fees recorded** in WHMCS when Revolut provides fee data.
- **Transaction details** shown in the WHMCS transaction information view.
- **Your references.** Choose the payment and refund references and descriptions your customers see, with invoice, client, amount and company placeholders.
- **Matches your theme.** The checkout picks up your WHMCS theme's button colour and card style.
- **Sandbox and production** environments, with a command-line setup tool that saves your keys and registers the webhook without keys passing through a browser.

## Requirements

- WHMCS 8.2 or later (tested with WHMCS 9.1 on PHP 8.3)
- PHP 7.4 or later with cURL and JSON
- A Revolut Business account with Merchant (card acceptance) enabled
- HTTPS on your WHMCS site

## Getting started

1. Download the latest release zip and upload its `modules/gateways/` folder to your WHMCS installation.
2. Activate **Revolut Merchant Gateway** under Configuration → Apps & Integrations.
3. Enter your Revolut Merchant API keys and choose Sandbox or Production.
4. Register the webhook. The included setup tool does this for you, or follow the step-by-step guide.

Full installation, webhook and testing instructions are in the documentation.

## Support

Documentation, release notes and source code are on GitHub. Report issues or request features through GitHub Issues.

*Revolut and the Revolut logo are trademarks of Revolut Ltd, used with permission. This module is developed by Cloudtria Limited and is not an official Revolut or WHMCS product.*
