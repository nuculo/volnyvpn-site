---
title: "Windows Setup Guide"
linkTitle: "Windows Setup"
weight: 2
description: "Install and configure VolnyVPN on Windows 10 and Windows 11: TUN vs System Proxy modes, split tunneling, and Windows Defender notes."
---

VolnyVPN supports **Windows 10 (64-bit / ARM64)** and **Windows 11 (22H2+)** via both the **VolnyVPN Native Desktop Beta** and compatible `sing-box` / Xray clients (**Hiddify** and **v2rayTun**).

{{% steps %}}

### Step 1: Install the Windows Client

Download the latest Windows installer from the [**Download Hub**](/download/) (or via [`@volnyvpn_bot`](https://t.me/volnyvpn_bot)). For TUN mode (full-device virtual network adapter), run the installer with **Administrator** privileges when prompted by Windows UAC.

### Step 2: Import Your Subscription URL

Copy your `https://...` subscription URL from `@volnyvpn_bot`, open the client, and click **+ Add Profile → Add from Clipboard** (or tap the **1-Click Import** link directly in Telegram Desktop). Set **Auto-Update Interval** to `6` or `12` hours so node updates stay synchronized.

### Step 3: Select Operating Mode & Connect

Choose **System Proxy** (no admin elevation required; routes browsers and proxy-aware apps) or **VPN / TUN Mode** (routes all TCP/UDP traffic including games, CLI tools, and voice apps), then click **Connect**.

{{% /steps %}}

## TUN Mode vs. System Proxy Mode

| Mode | Admin Rights Required? | What Gets Routed | Best For |
| :--- | :--- | :--- | :--- |
| **System Proxy** | No | Chrome, Edge, Firefox, Telegram, Discord, VS Code | Corporate laptops without local Admin rights; quick browser-only access. |
| **VPN / TUN (Wintun)** | Yes (one-time service install) | Every TCP, UDP, and DNS packet system-wide | Gaming, Docker/WSL2, voice/video calls, and apps that ignore OS proxy settings. |

{{< callout type="info" >}}
**Clean Proxy Restoration:** Always disconnect or exit cleanly from the system tray before shutting down if using System Proxy mode. If a power loss leaves Windows proxy settings active, go to **Windows Settings → Network & Internet → Proxy** and toggle **Use a proxy server** to **Off**.
{{< /callout >}}

## Split Tunneling (Direct Access for Local Services)

To keep local banking portals, government e-services, and LAN printers on your direct ISP IP while routing international traffic through VolnyVPN:

1. Open **Settings → Routing / Region Rules** in your client.
2. Set your local region preset (or add direct domain suffixes such as `.local`, `.lan`, and local regional domains to **Bypass / Direct**).
3. In TUN mode, you can also exclude specific `.exe` binaries (for example, local game launchers or tax tokens) under **Per-App Split Tunneling**.

## Troubleshooting on Windows

{{< tabs >}}
  {{< tab name="SmartScreen / Defender" selected=true >}}
**Why does Windows SmartScreen warn on beta builds?**
Public beta installers of the native VolnyVPN client or open-source `sing-box` cores may trigger a *"Windows protected your PC"* prompt before EV reputation accumulates, or Windows Defender may flag heuristic TUN drivers (`wintun.dll`).

1. Verify your installer's SHA-256 checksum against `@volnyvpn_bot` first.
2. Click **More info → Run anyway** on the SmartScreen dialog.
3. If Defender quarantines the core binary during updates, add `%ProgramFiles%\VolnyVPN` (or your client folder) under **Windows Security → Virus & threat protection → Exclusions**.
  {{< /tab >}}
  {{< tab name="Connected, No Internet" >}}
1. **Check System Clock:** VLESS-Reality and TLS 1.3 require your Windows clock to be within **60 seconds** of real UTC time. Go to **Settings → Time & Language → Date & time** and click **Sync now**.
2. **Conflicting VPN Adapters:** Disable any background WireGuard, Cisco AnyConnect, Cloudflare WARP, or third-party "DPI goodbye" packet manglers (`WinDivert`). Running two packet interceptors simultaneously drops SYN/ACK packets.
3. **Switch Transport:** In your server list, switch from an automatic UDP node (`Hysteria 2`) to a **Stealth TCP (`VLESS-Reality`)** node in Stockholm, Helsinki, or Frankfurt.
  {{< /tab >}}
  {{< tab name="WSL2 & Docker" >}}
When using **TUN Mode** alongside WSL2 on Windows 11, enable `networkingMode=mirrored` in `%USERPROFILE%\.wslconfig` or enable **Strict Route = Off** in client TUN settings so WSL2 virtual switches (`vEthernet (WSL)`) do not collide with the Wintun routing metric.
  {{< /tab >}}
{{< /tabs >}}
