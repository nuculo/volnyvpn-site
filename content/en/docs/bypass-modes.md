---
title: "Connection Modes & Whitelist Bypass"
linkTitle: "Bypass Modes"
weight: 5
description: "Understand VolnyVPN's anti-DPI transport stack: Stealth VLESS-Reality TCP, High-Speed Hysteria 2 UDP, and AmneziaWG-ready tunnels."
---

Modern censorship firewalls no longer just block IP addresses—they perform **stateful Deep Packet Inspection (DPI)**, throttle unrecognized **UDP/QUIC** flows, actively probe suspected proxy ports, and enforce **SNI/CIDR whitelists** on mobile towers.

VolnyVPN bundles complementary transport protocols inside a single auto-updating `sub-url` so you can switch modes in one tap without changing subscriptions.

## Protocol Architecture Comparison

| Transport Mode | Underlying Wire Protocol | Primary Strength | When to Choose It |
| :--- | :--- | :--- | :--- |
| **Stealth (`VLESS-Reality`)** | TCP `:443` · TLS 1.3 + XTLS-Vision | Zero-fingerprint TLS handshake indistinguishable from top global CDNs; immune to active probing. | **Default everyday mode**; strict mobile LTE/5G networks, public Wi-Fi, and ISP SNI whitelists. |
| **High-Speed (`Hysteria 2`)** | UDP · Custom HTTP/3 QUIC + Brutal CC | Eliminates TCP head-of-line blocking; sustains full gigabit speed even over 5–15% packet loss. | High-bitrate **4K/8K streaming**, large downloads, and congested evening broadband links. |
| **AmneziaWG-Ready (`AWG`)** | Obfuscated UDP WireGuard framing | Randomized packet headers, junk-packet injection, and low CPU overhead on routers. | Keenetic / OpenWrt home routers, gaming consoles, and ultra-low-latency UDP gaming. |

## Deep Dive: Choosing the Right Mode

{{< tabs >}}
  {{< tab name="Stealth TCP (VLESS-Reality)" selected=true >}}
### How VLESS-Reality Defeats Active DPI & Whitelists
Traditional VPNs (OpenVPN, plain WireGuard, Shadowsocks) expose distinctive handshake byte signatures or custom TLS certificates that DPI boxes flag within milliseconds.

- **Authentic TLS 1.3 Camouflage:** VLESS-Reality eliminates self-signed or telltale Let's Encrypt proxy certificates. To any passive observer or active censor probe, our node completes a genuine TLS 1.3 handshake matching high-reputation cloud/CDN infrastructure.
- **XTLS-Vision Flow Control:** Prevents nested "TLS-in-TLS" packet-length fingerprints during initial handshake bursts.
- **Best for Strict Mobile Networks:** Whenever cellular operators tighten tower whitelists or drop UDP packets entirely, select any **`Reality / Stealth`** entry in your VolnyVPN server list.
  {{< /tab >}}
  {{< tab name="High-Speed UDP (Hysteria 2)" >}}
### Why Hysteria 2 Crushes ISP Throttling & Lossy Wi-Fi
Standard TCP slows down drastically whenever an international backbone link drops even 1% of packets. Meanwhile, ISPs frequently rate-limit standard WireGuard or raw QUIC headers.

- **HTTP/3 Masquerading + Salamander Obfuscation:** Wraps encrypted datagrams so middleboxes see standard web HTTP/3 traffic—or scrambled high-entropy UDP immune to signature matching.
- **Congestion Control Tuned for Real Links:** Maintains steady throughput across transatlantic or trans-Eurasian hops without sawtooth speed collapses.
- **Note:** If a corporate firewall or mobile carrier blocks **all** UDP ports (`:443` included), fall back to **Stealth TCP (`VLESS-Reality`)**.
  {{< /tab >}}
{{< /tabs >}}

## Edge Locations {#edge-locations}

Every VolnyVPN subscription grants access to our low-latency multi-homed edge footprint:

| Location | Code | Typical Best Use Case |
| :--- | :--- | :--- |
| **Stockholm, Sweden** | `SE` | Ultra-low Nordic/Baltic latency (< 18–30 ms from Northern/Eastern Europe), Tier-1 Telia/Arelion peering. |
| **Helsinki, Finland** | `FI` | Shortest optical path for Northern regions; rock-solid streaming and developer tooling access. |
| **Warsaw, Poland** | `PL` | Low-ping Central European gaming, voice calls, and low-jitter cloud API access. |
| **Frankfurt, Germany** | `DE` | DE-CIX European internet exchange hub—ideal for global SaaS, AI APIs, and financial terminals. |
| **Almaty, Kazakhstan** | `KZ` | Optimal Central Asian routing and low-latency regional connectivity. |
| **Istanbul, Türkiye** | `TR` | Fast Southern Europe / Caucasus / MENA gateway with direct regional peering. |
| **US East (Virginia / NY)** | `US` | Native US IP egress for US-only AI platforms, media libraries, and cloud workloads. |
