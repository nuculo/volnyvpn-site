---
inclusion: always
---

# VolnyVPN Product & Brand Steering

## Identity & Positioning
- **Product:** VolnyVPN (`https://volnyvpn.com`) by **Nuculo Incorporated**.
- **Core Value Proposition:** High-speed, censorship-resistant VPN engineered to bypass Deep Packet Inspection (DPI / TSPU), ISP QUIC throttling, and mobile carrier SNI/CIDR whitelists without throughput degradation.
- **Primary Acquisition & Provisioning Channel:** Telegram bot [`@volnyvpn_bot`](https://t.me/volnyvpn_bot) issuing auto-updating encrypted subscription URLs (`sub-url`).

## Architectural Pillars (Keep Technical Claims Accurate)
1. **Anti-DPI Transport Stack:** `VLESS-Reality` (TCP `:443`, authentic TLS 1.3 + XTLS-Vision), `Hysteria 2` (high-throughput loss-resilient UDP / HTTP/3 masquerading), and `AmneziaWG-ready` obfuscated UDP framing.
2. **Immutable Zero-Disk Infrastructure:** Edge relays run on read-only **Fedora CoreOS** and **Flatcar Container Linux** containers in volatile RAM (`tmpfs`) with zero activity logs.
3. **Global Edge Footprint:** Direct low-latency routes in **Stockholm (`SE`), Helsinki (`FI`), Warsaw (`PL`), Frankfurt (`DE`), Almaty (`KZ`), Istanbul (`TR`), and US East (`US`)**.
4. **Client Ecosystem:** Pairs the official **VolnyVPN Native Client (Beta)** with instant **1-click deep-link imports** (`v2rayTun`, `Hiddify`, `Streisand`, `sing-box`) across Windows, iOS, Android, macOS, and Linux.
5. **Payment Rails:** **Telegram Stars** (SBP-friendly), **TON / USDT** crypto, and international cards via **Stripe**—managed inside `@volnyvpn_bot` without requiring email/phone sign-up on the website.

## Editorial & Anti-Slop Rules
- **Tone:** Plain, direct, human-crafted clarity (Mullvad / Tailscale / Amnezia benchmark). Write for everyday users first, with a dedicated compact technical block for network engineers.
- **Strict Bans:** Never use pill badges above H1, walls of identical stock-icon cards on the homepage, em-dashes (`—`), or LLM buzzwords ("Unthrottled", "Frictionless", "Seamless", "Substrate", "Unfiltered Connectivity", "Carrier-grade", "Empower", "Next-gen", "бесшовный", "непревзойдённый").
- **Credential Hygiene:** Always remind users never to paste raw `sub-url` tokens or unredacted profile exports into public chats; document key rotation via `@volnyvpn_bot`.
