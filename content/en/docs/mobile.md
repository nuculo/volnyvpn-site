---
title: "iOS & Android Setup Guide"
linkTitle: "iOS & Android"
weight: 3
description: "Set up VolnyVPN on iPhone, iPad, and Android in under a minute using 1-click deep links, battery exemptions, and LTE/5G carrier tuning."
---

Mobile networks apply the strictest Deep Packet Inspection (DPI), SNI filtering, and carrier-grade NAT/whitelist policies. VolnyVPN's mobile profiles include both **VLESS-Reality** (TLS camouflage) and **Hysteria 2** (high-speed loss-resilient UDP) so your phone stays connected seamlessly across Wi-Fi and LTE/5G handoffs.

## Quick Setup by Mobile OS

{{< tabs >}}
  {{< tab name="iOS & iPadOS (iPhone / iPad)" selected=true >}}
{{% steps %}}

### Step 1: Install v2rayTun or Streisand

Download [**v2rayTun**](https://apps.apple.com/app/v2raytun/id6476628951) (recommended for clean UI and auto-updating subscriptions) or [**Streisand**](https://apps.apple.com/app/streisand/id6450534064) from the Apple App Store.

### Step 2: Tap 1-Click Import in Telegram

Open [`@volnyvpn_bot`](https://t.me/volnyvpn_bot), open **My Key**, and tap **Import to iOS (v2rayTun)**. iOS will open the app and register your VolnyVPN subscription automatically. *(Alternatively, copy your `sub-url` and tap `+` → **Import from Clipboard**).*

### Step 3: Approve the iOS VPN Configuration

Tap the main power toggle. When iOS displays *"Would Like to Add VPN Configurations"*, tap **Allow** and confirm with Face ID, Touch ID, or your device passcode.

{{% /steps %}}
  {{< /tab >}}
  {{< tab name="Android & Android TV" >}}
{{% steps %}}

### Step 1: Install VolnyVPN Beta APK or v2rayTun / Hiddify

Download the signed **VolnyVPN Android ARM64 APK** from [`@volnyvpn_bot`](https://t.me/volnyvpn_bot), or install **v2rayTun** / **Hiddify** from Google Play via our [**Download Hub**](/download/).

### Step 2: Import Your Subscription URL

Tap **1-Click Import for Android** inside `@volnyvpn_bot`, or tap `+` → **Add from Clipboard** inside the app to register your auto-updating `sub-url`.

### Step 3: Accept Android `VpnService` Prompt & Exempt Battery

Tap **Connect** and approve the standard Android system connection request. Then disable aggressive background killing (see below) so the tunnel never drops while your screen is locked.

{{% /steps %}}
  {{< /tab >}}
{{< /tabs >}}

## Preventing Background Disconnects on Android

Manufacturers such as Xiaomi (HyperOS/MIUI), Samsung (One UI), Honor, Realme, and OnePlus aggressively terminate background network services unless exempted:

1. **Battery Usage:** Long-press the VPN app icon → **App Info → Battery** → select **Unrestricted** (disable *Optimize battery usage*).
2. **Always-On VPN:** Open **Android Settings → Network & Internet → VPN → Gear icon next to VolnyVPN / v2rayTun** → enable **Always-on VPN** *(leave "Block connections without VPN" off if you need captive-portal hotel/airport Wi-Fi logins)*.
3. **Per-App Split Bypass:** Inside app routing settings, enable **Bypass Selected Apps** for local banking apps, transit passes, and local food-delivery apps that block foreign IPs.

## Carrier LTE / 5G Optimization Tips

{{< callout type="important" >}}
**Stuck on mobile data while Wi-Fi works fine?** Some mobile carriers temporarily enforce strict **CIDR/SNI whitelists** on cellular towers. Switch your active profile node to a **Stealth Whitelist-Bypass (`Reality TCP`)** endpoint—see our [**Connection Modes & Whitelist Bypass**](/docs/bypass-modes/) guide.
{{< /callout >}}

- **Disable iCloud Private Relay / Browser Secure DNS Overlaps:** On iOS, running iCloud Private Relay simultaneously with a full-tunnel VPN causes double-encapsulation latency spikes. VolnyVPN already encrypts all DNS queries inside the tunnel.
- **MTU on 4G/5G:** VolnyVPN profiles pre-tune tunnel MTU (`1360–1400`) to prevent packet fragmentation on IPv6-only mobile carriers (DS-Lite / 464XLAT).
- **Refresh Subscriptions Weekly:** Pull down on the subscription card (or tap the refresh icon) whenever `@volnyvpn_bot` announces newly rotated carrier-friendly edge IPs.
