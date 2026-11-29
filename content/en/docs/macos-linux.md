---
title: "macOS & Linux Setup Guide"
linkTitle: "macOS & Linux"
weight: 4
description: "Configure VolnyVPN on macOS (Apple Silicon & Intel) and Linux desktops or servers with GUI apps, sing-box CLI, and systemd TUN permissions."
---

VolnyVPN runs natively on **macOS (`arm64` M1–M4 & Intel `x86_64`)** and **Linux (`x86_64` & `aarch64`)** across both graphical desktop environments and headless developer workstations.

## macOS Setup (Ventura, Sonoma & Sequoia)

{{% steps %}}

### Step 1: Install a Universal macOS Client

Install [**v2rayTun for macOS**](https://apps.apple.com/app/v2raytun/id6476628951) directly from the Mac App Store, or grab **Hiddify / VolnyVPN macOS Beta** from the [**Download Hub**](/download/).

### Step 2: Grant Network Extension & System Permissions

On first connect, macOS prompts you to allow the **Network Extension** (`System Settings → General → Login Items & Extensions → Network Extensions`). Click **Allow** and authenticate with Touch ID.

### Step 3: Import Your `sub-url` & Pick Routing Mode

Paste your VolnyVPN subscription URL from [`@volnyvpn_bot`](https://t.me/volnyvpn_bot). Choose **TUN Mode** for full system coverage (Terminal `git`, `curl`, Homebrew, Docker Desktop, and browsers) or **System Proxy** for browser-only routing.

{{% /steps %}}

{{< callout type="info" >}}
**Gatekeeper Note for Direct `.dmg` Downloads:** If installing an unsigned beta `.dmg` outside the Mac App Store, run `xattr -cr /Applications/VolnyVPN.app` in Terminal once after dragging to `/Applications` so macOS Gatekeeper clears the quarantine flag cleanly.
{{< /callout >}}

---

## Linux Setup {#linux-setup}

On Ubuntu, Debian, Fedora, Arch, and NixOS, you can run either a **Desktop GUI** (VolnyVPN Linux `.tar.gz` Beta / Hiddify AppImage) or a lightweight **`sing-box` systemd daemon**.

{{< tabs >}}
  {{< tab name="Desktop GUI (GNOME / KDE)" selected=true >}}
1. Download the **VolnyVPN Linux `x86_64` Beta** archive (or Hiddify `.AppImage`) from the [**Download Hub**](/download/) and verify `SHA256SUMS`.
2. Extract and ensure FUSE / TUN prerequisites exist:
   ```bash
   # Ubuntu / Debian
   sudo apt update && sudo apt install -y libayatana-appindicator3-1 libfuse2 iproute2
   ```
3. **System Proxy vs. TUN on Linux:**
   - **System Proxy mode** automatically configures GNOME `gsettings` (`org.gnome.system.proxy`) for Chromium, Firefox, and Electron apps without root privileges.
   - **TUN mode** creates a virtual `tun0` interface capturing every socket on the machine. Grant `CAP_NET_ADMIN` to the core binary once so it never needs full `sudo` UI elevation:
     ```bash
     sudo setcap cap_net_admin,cap_net_bind_service=+ep ./volnyvpn-core
     ```
  {{< /tab >}}
  {{< tab name="Headless CLI & systemd" >}}
Power users and remote devboxes can consume VolnyVPN profiles directly with `sing-box` (`>= 1.10`):

1. Install official `sing-box` from its upstream repository:
   ```bash
   curl -fsSL https://sing-box.app/install.sh | sudo sh
   ```
2. Export your VolnyVPN `sing-box` profile from your client (or fetch your `sub-url` using `User-Agent: SFA/1.10` into `/etc/sing-box/config.json` with `chmod 600 /etc/sing-box/config.json`).
3. Enable and start the `systemd` unit:
   ```bash
   sudo systemctl enable --now sing-box
   sudo journalctl -u sing-box -f
   ```
4. Verify your egress edge route and zero DNS leaks:
   ```bash
   curl -4s https://cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc=|warp="
   ```
  {{< /tab >}}
{{< /tabs >}}

## DNS & `systemd-resolved` Tips on Linux

- Ensure `/dev/net/tun` is present (`ls -l /dev/net/tun` — standard on all desktop kernels; on LXC/Proxmox containers, enable `lxc.cgroup2.devices.allow: c 10:200 rwm`).
- VolnyVPN TUN profiles enable `auto_route` and `strict_route` with encrypted DNS hijack so `systemd-resolved` never leaks plaintext UDP `:53` queries to your local ISP gateway.
