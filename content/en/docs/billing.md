---
title: "Plans, Devices & Payment Methods"
linkTitle: "Plans & Billing"
weight: 6
description: "Simple, private VolnyVPN billing via Telegram Stars (SBP-friendly), TON & USDT cryptocurrency, or international Stripe bank cards."
---

VolnyVPN by **Nuculo Incorporated** separates payment rails from network tunnel state. We require **no email registration, no phone number on the website, and no billing address** to generate your encrypted subscription link. Everything is managed directly inside [`@volnyvpn_bot`](https://t.me/volnyvpn_bot).

## Supported Payment Methods

| Payment Method | Settlement Speed | Region & Card Compatibility | Privacy Notes |
| :--- | :--- | :--- | :--- |
| **Telegram Stars (`XTR`)** | Instant (< 5s) | Works globally & locally (including **SBP / Fast Payment System** via official `@PremiumBot` top-up). | Native Telegram checkout; VolnyVPN never sees your bank card number. |
| **TON & USDT Crypto** | ~10–45 seconds | Borderless on-chain (`TON`, `USDT-TON`, `USDT-TRC20`). | Non-custodial wallet transfer; zero banking intermediaries. |
| **Bank Cards (Stripe)** | Instant | International **Visa, Mastercard, Apple Pay & Google Pay**. | Tokenized PCI-DSS Level 1 checkout hosted directly by Stripe. |

{{< callout type="info" >}}
**Paying Locally with SBP / Local Cards via Telegram Stars:** Open [`@volnyvpn_bot`](https://t.me/volnyvpn_bot), select **Pay with Telegram Stars**, and complete the top-up via Telegram's official payment sheet (or `@PremiumBot`). Your subscription activates automatically the moment Telegram confirms the Stars transaction.
{{< /callout >}}

## Subscription Plans & Multi-Device Allowance

Every VolnyVPN plan includes **all 7 global edge locations**, **unlimited bandwidth without fair-use throttling**, and **all anti-DPI protocols** (`VLESS-Reality`, `Hysteria 2`, and `AmneziaWG-ready` endpoints):

- **Personal Multi-Device Access:** Use a single `sub-url` simultaneously across your **phone, laptop, tablet, and home PC** (up to **5 concurrent active devices** on standard plans, with family/team upgrades available directly inside `@volnyvpn_bot`).
- **Flexible Durations:** Choose **Monthly**, **6-Month**, or **Annual** billing inside [`@volnyvpn_bot`](https://t.me/volnyvpn_bot). Unused days stack automatically whenever you renew early.
- **No Surprise Auto-Drain:** Crypto and Telegram Stars renewals send a polite reminder in Telegram before expiry rather than silently charging your card without consent.

## Managing Devices & Reissuing Keys

{{% steps %}}

### Checking Remaining Days & Device Slots

Open [`@volnyvpn_bot`](https://t.me/volnyvpn_bot) and tap **My Subscription**. You will see your expiration timestamp and active subscription URL.

### Adding a New Phone or Laptop

You do **not** need to buy a second key. Simply tap **1-Click Import** (or paste your existing `sub-url`) on your new device, staying within your concurrent device limit.

### Rotating a Compromised Link (`Reissue Key`)

Sold an old laptop or accidentally shared a screenshot containing your `sub-url`? Tap **My Subscription → Reissue Link** in `@volnyvpn_bot`. The old token is revoked across all edge nodes within minutes, and you receive a fresh `sub-url` with your remaining subscription time intact.

{{% /steps %}}
