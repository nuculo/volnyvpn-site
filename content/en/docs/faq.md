---
title: "Troubleshooting & Security FAQ"
linkTitle: "Security & FAQ"
weight: 7
description: "Technical security architecture of VolnyVPN's immutable Fedora CoreOS / Flatcar nodes, DNS leak protection, and step-by-step connection fixes."
---

## Security & Privacy Architecture

### Why does VolnyVPN run on immutable Fedora CoreOS & Flatcar Linux nodes?
Conventional VPN providers deploy mutable Ubuntu/Debian virtual machines with persistent ext4/XFS disks, SSH root logins, and `/var/log` rotation, leaving forensic artifacts if a datacenter rack is seized or inspected.

VolnyVPN edge relays are provisioned declaratively via **Ignition / Butane** onto **Fedora CoreOS** and **Flatcar Container Linux**:
- **Read-Only Root Filesystem (`/usr`):** System binaries are cryptographically verified (`dm-verity` / OSTree) and immutable at runtime.
- **Zero-Disk Activity State:** Proxy workers run inside isolated rootless/locked containers backed purely by volatile RAM (`tmpfs`), with access logs explicitly disabled (`loglevel: none`) at process startup.
- **Provider-Blind Workloads:** No browsing history, DNS queries, destination IPs, or session timestamps are ever written to block storage.

### How does VolnyVPN prevent DNS & WebRTC leaks?
When connected in **TUN Mode**, your client intercepts all local DNS queries (`:53`) and forwards them **inside the encrypted VPN tunnel** over **DNS-over-HTTPS (DoH) / DNS-over-TLS (DoT)** resolvers located at the exit edge, never to your local ISP's DNS servers. IPv6 leaks are prevented via strict dual-stack tunnel routing or IPv6 block rules when an upstream network lacks native IPv6.

---

## Connection Troubleshooting

{{< tabs >}}
  {{< tab name="Stuck Connecting on Mobile" selected=true >}}
**Symptom:** The app shows *Connecting* or connected with `0 B/s` downlink on LTE/5G, while home Wi-Fi works normally.

1. **Refresh Your Subscription First:** Pull down or click **Update Subscription** in the app (over brief Wi-Fi if needed) so you have the latest rotated edge endpoints.
2. **Switch to Stealth TCP (`VLESS-Reality`):** Mobile carriers frequently drop UDP (`Hysteria 2`) during peak congestion or regional filtering events. Pick a **Stockholm (`SE`)**, **Helsinki (`FI`)**, or **Frankfurt (`DE`)** `Reality` node.
3. **Toggle Airplane Mode for 10 Seconds:** Forces your modem to obtain a fresh carrier CGNAT lease and clear stale conntrack entries.
  {{< /tab >}}
  {{< tab name="Handshake / TLS Errors" >}}
**Symptom:** Logs display `tls: bad record MAC`, `reality: invalid auth`, or immediate `EOF`.

1. **Synchronize Device Time (`NTP`):** VLESS-Reality cryptographically binds timestamps to prevent replay attacks. Enable **Set time automatically** in Windows, macOS, iOS, or Android settings; even a 90-second clock drift causes instant rejection.
2. **Disable Antivirus "HTTPS Scanning":** Third-party desktop suites (Kaspersky, Avast, ESET, Bitdefender) inject local root CAs to Man-in-the-Middle port `:443`, breaking Reality's authentic TLS handshake. Exclude the VPN client executable from *Encrypted Connection Scanning*.
  {{< /tab >}}
  {{< tab name="Slow Speeds or Buffering" >}}
1. **Try `Hysteria 2` on Broadband:** If your home fiber ISP throttles single-stream TCP connections to foreign ASNs, switch from `Reality TCP` to a **`Hysteria 2 UDP`** profile for instant multi-hundred-Mbps recovery.
2. **Pick the Closest Geographic Hub:** Choose **Helsinki / Stockholm / Warsaw / Frankfurt** in Europe, **Almaty** in Central Asia, **Istanbul** in Türkiye/MENA, or **US East** in North America rather than routing European traffic through Virginia.
3. **Check Double-VPN Conflicts:** Ensure browser proxy extensions, Cloudflare WARP, or router-level VPN clients aren't running underneath VolnyVPN at the same time.
  {{< /tab >}}
{{< /tabs >}}

## Safe Diagnostic Reporting

{{< callout type="warning" >}}
**Never share raw `sub-url` links or full JSON exports.** When contacting support via [`@volnyvpn_bot`](https://t.me/volnyvpn_bot), always redact your subscription URL and UUID. Share only your client version, OS, ISP/carrier name, and selected edge city (e.g., *"Android 16 · v2rayTun · LTE · Frankfurt Reality"*).
{{< /callout >}}
