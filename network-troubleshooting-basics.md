# Basic Windows Network Troubleshooting

A quick helpdesk checklist for diagnosing common "no internet" or connectivity issues on Windows PCs.

## 1. Physical & Quick Checks First

- Confirm Airplane Mode is off and Wi-Fi is connected to the correct SSID.
- For Ethernet (LAN): check both ends of the cable, look for blinking link lights on the PC port/switch port, and try a known-good cable or port if there is no link.
- Check whether other devices on the same network are affected (helps separate a single-PC problem from an office router/ISP outage).

## 2. Essential Command Prompt (`cmd`) Checks

Open Command Prompt and run these in order:

```cmd
ipconfig /all
```
Checks your IPv4 address, Subnet Mask, Default Gateway (router), and DNS servers.
- If your IPv4 starts with **`169.254.x.x`**, the PC could not reach the DHCP server to get a valid IP address.

```cmd
ipconfig /release
ipconfig /renew
```
Releases the current IP lease and asks the router/DHCP server for a fresh IP address.

```cmd
ipconfig /flushdns
```
Clears stale or corrupted cached DNS entries.

```cmd
ping 8.8.8.8
ping google.com
```
- If `ping 8.8.8.8` **succeeds** but `ping google.com` **fails**, your raw internet connection works and the problem is **DNS**.
- If **both fail**, try pinging your Default Gateway (from `ipconfig`) to check whether you can reach the local router.

```cmd
tracert google.com
```
Shows each network hop along the route so you can see where packets stop responding.

## 3. Quick Concept Reference

| Term | Plain-English Meaning |
| --- | --- |
| **IP Address** | A device's unique address on the network (e.g., `192.168.1.25`). |
| **Subnet Mask** | Defines which devices belong to the same local network (commonly `255.255.255.0`). |
| **DHCP** | Automatically assigns IP addresses, gateway, and DNS settings when devices join the network. |
| **DNS** | Translates website names (like `google.com`) into numeric IP addresses. |
| **Router** | Connects the local office/home network to the internet. |
| **Switch** | Connects multiple wired PCs, printers, and access points together inside the office. |
| **VPN** | Creates a secure tunnel so remote staff can safely reach internal company resources. |
| **RBAC** | Role-Based Access Control: giving users access only to the folders, apps, and permissions required for their job. |
