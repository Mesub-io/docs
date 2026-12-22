# Mesub docs

The documentation of [Mesub](https://mesub.io), a non-custodial Solana payment
processor: subscriptions and one-time sales, paid straight to your wallet.

Mesub sells access two ways: a subscription charged every period, or a
one-time sale of lifetime access or a pass. The money goes from the customer's
wallet straight to the merchant's, Mesub never holds it, and the merchant's
server asks Mesub one question for both: who has access. These pages explain
how to build on it.

## What is in it

**Guides**

| Page                           | What it covers                                                               |
| ------------------------------ | ---------------------------------------------------------------------------- |
| First subscriber               | What you need, then a plan, an API key, the routes and a button              |
| How it works                   | The flow from a click to a renewal, and the on-chain accounts behind it      |
| API key                        | Creating the key, putting it on a server, rotating it                        |
| Check access                   | `hasAccess`, the guards, `GET /v1/access`, its answer and its errors         |
| Lifecycle                      | Every status, late payments and retries, cancelling, why one ends            |
| Webhooks                       | The endpoint, the handler, testing it, the events and their bodies           |
| React widget                   | The subscribe, manage and buy buttons of `@mesub/react`                      |
| Subscribe from your server     | Create, sign in the browser, submit, without the widget                      |
| Manage from your server        | Cancel, resume, close, and a subscription's payments                         |
| Stop a customer                | From the dashboard or the API, when access ends, letting them back           |
| Free trials                    | Package versions, lengths, the charge dates, cancelling, webhooks, errors    |
| Sell access once               | Offers paid once: lifetime or a pass, created, edited, archived, reactivated |
| Plans and offers in one access | One slug for plans and offers, a plan declined into passes and lifetime      |
| Checkout links                 | A link per customer, what the buyer pays with the fee, reading purchases     |
| Test with the fake             | The fake Mesub of `@mesub/node/testing`                                      |
| Troubleshooting                | Why an integration fails and the page that fixes it                          |
| Pricing and limits             | The tiers, offers and purchases, the fees on a sale, the rate limits         |
| Organizations                  | Members and roles, the organization wallet, To sign, Billing                 |
| Changelog                      | What changed for developers, newest first                                    |
| MCP                            | The hosted server an agent reads and manages a project through               |
| Skills                         | The agent skills that write a Mesub integration in your codebase             |

**API reference**

One page per route and per webhook event, with its parameters, its answers,
its error codes, samples in cURL, `@mesub/node` and `fetch`, and a panel to try
the request from the page. It is drawn from one OpenAPI file, served at
`/openapi.json`.

Code examples are given for Express, Next.js and NestJS wherever the three
differ.

## The SDKs it documents

- [`@mesub/node`](https://github.com/Mesub-io/node-sdk), for your server. It is
  enough on its own.
- [`@mesub/react`](https://github.com/Mesub-io/react-sdk), optional: the
  subscribe and manage buttons for your pages, and from 0.1.6 the buy button
  of an offer.

## For AI agents

The whole documentation is readable as plain Markdown:

- `/llms.txt` is the index, and `/llms-full.txt` holds every page in one file.
- Each page is also served as Markdown at its own address followed by `.md`.

## Who writes it

This documentation is written and maintained by the Mesub team. It is built
with [Holocron](https://holocron.so).
