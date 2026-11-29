---
title: "60-Second Quick Start"
linkTitle: "Quick Start"
weight: 1
description: "Connect to VolnyVPN in 60 seconds: generate your auto-updating subscription URL in Telegram, install the client, and tap Connect."
---

VolnyVPN eliminates manual server configs, `.ovpn` files, and port guesswork. A single encrypted **Subscription URL (`sub-url`)** connects all your devices to our Stockholm, Helsinki, Warsaw, Frankfurt, Almaty, Istanbul, and US East edge nodes.

{{% steps %}}

### Step 1: Get Your Subscription Link in `@volnyvpn_bot`

Open [**@volnyvpn_bot**](https://t.me/volnyvpn_bot) in Telegram and tap **Start**. Choose a trial or plan (Telegram Stars, TON/USDT, or Stripe card) to receive your personal `https://...` subscription URL and **1-Click Import** buttons.

### Step 2: Install the App for Your Device

Visit the [**Download Hub**](/download/) and install the VolnyVPN Native Beta or a recommended 1-click compatible client (**v2rayTun** on iOS/Android/macOS, **Hiddify** on Windows/Linux). Tap the **Add to App** button directly inside `@volnyvpn_bot`—or paste your `sub-url` once via **Add Profile from Clipboard**.

### Step 3: Select Automatic or Stealth Mode & Tap Connect

Tap the central **Connect** button. Your client automatically pings available VolnyVPN relays, negotiates a DPI-resistant **VLESS-Reality** or **Hysteria 2** tunnel, and routes DNS over encrypted channels inside the tunnel.

{{% /steps %}}

{{< callout type="warning" >}}
**Keep your `sub-url` private.** Your subscription URL acts as your personal bearer credential across your device allowance. Never paste it into public forums or unredacted screenshots—if exposed, rotate it immediately in [`@volnyvpn_bot`](https://t.me/volnyvpn_bot) under **My Key → Reissue Link**.
{{< /callout >}}

## Platform & Architecture Guides

Choose a guide below for OS-specific tuning, split-tunnel rules, and strict mobile whitelist bypass:

{{< cards cols="2" >}}
  {{< card link="/docs/windows/" title="Windows Setup Guide" subtitle="TUN vs System Proxy modes, split tunneling for local apps, and Windows Defender notes." icon="desktop-computer" >}}
  {{< card link="/docs/mobile/" title="iOS & Android Setup Guide" subtitle="1-click deep-link import, background battery settings, and LTE/5G carrier tips." icon="device-mobile" >}}
  {{< card link="/docs/macos-linux/" title="macOS & Linux Setup Guide" subtitle="Apple Silicon & Intel GUI setup, Linux CLI / systemd units, and TUN permissions." icon="terminal" >}}
  {{< card link="/docs/bypass-modes/" title="Connection Modes & Whitelist Bypass" subtitle="When to pick Stealth VLESS-Reality TCP vs High-Speed Hysteria 2 UDP." icon="shield-check" >}}
  {{< card link="/docs/billing/" title="Plans, Devices & Payment Methods" subtitle="Telegram Stars (SBP), TON/USDT crypto, Stripe cards, and multi-device limits." icon="credit-card" >}}
  {{< card link="/docs/faq/" title="Troubleshooting & Security FAQ" subtitle="Immutable Fedora CoreOS/Flatcar nodes, DNS leak protection, and fixing stuck handshakes." icon="lock-closed" >}}
{{< /cards >}}
