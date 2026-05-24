# Wireshark Network Traffic Analysis
**CSN 150 Final Project | Aasiyah Negm | May 2026**

---

## Project Overview

This project uses **Wireshark**, a free and open-source network packet analyzer, to capture and analyze live network traffic. The goal is to demonstrate how data travels across a network, identify unencrypted traffic, and show the kinds of background activity happening on a typical computer — all without the user's awareness.

Wireshark is one of the most widely used tools in cybersecurity, used by network engineers, security analysts, and penetration testers worldwide.

**Resources:**
- [Wireshark Official Site](https://www.wireshark.org)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

---

## Installation Instructions

### Requirements
- Windows 10/11, macOS, or Linux
- Administrator/sudo access
- Wi-Fi or Ethernet connection

### Steps

**1. Download Wireshark**
- Go to [wireshark.org/download.html](https://www.wireshark.org/download.html)
- Select the installer for your operating system

**2. Run the Installer**
- Launch the downloaded installer
- Click Next through all default options
- When prompted to install **Npcap**, click Yes and keep all defaults
- Npcap is required — it allows Wireshark to capture packets on Windows

**3. Launch Wireshark**
- Open Wireshark from the Start Menu
- You will see a list of network interfaces on the home screen

**4. Start Capturing**
- Double-click your active interface (look for the one with a live activity graph — in this case, **Wi-Fi 3**)
- Packets will immediately begin scrolling in real time

---

## Captures Performed

### Capture 1 — Live Traffic Overview

Started a capture on Wi-Fi 3 and observed real-time packet flow including TCP, DNS, and HTTP protocols. Over 9,000 packets were captured within seconds, showing how active a typical network connection is even without active browsing.

![Live capture](screenshot1.png)

---

### Capture 2 — DNS Analysis
**Filter used:** `dns`

Filtered traffic to show only DNS (Domain Name System) queries. Results showed background DNS lookups to:
- `play.google.com` — Google Play services running in background
- `client.wns.windows.com` — Windows notification service
- `deff.nelreports.net` — Microsoft telemetry

This demonstrates that computers are constantly communicating with external servers even when the user is not actively browsing.

![DNS capture](screenshot2.png)

---

### Capture 3 — HTTP Traffic
**Filter used:** `http`

Filtered for plain HTTP (unencrypted) traffic. Captured GET requests to `/filestreamingservice/files/` from Windows background processes, sent over plain HTTP with no encryption.

![HTTP capture](screenshot3.png)

---

### Capture 4 — Protocol Hierarchy Statistics
**Menu:** Statistics → Protocol Hierarchy

Generated a breakdown of all protocols captured:
- 99.5% of packets used IPv4
- HTTP accounted for 94.9% of bytes transferred
- 1,862 total packets captured
- 4.25 MB of total data

![Protocol Hierarchy](screenshot4.png)

---

## Troubleshooting Notes & Challenges

| Challenge | Solution |
|---|---|
| Many network interfaces listed, unsure which to use | Selected the interface with a live activity graph next to it (Wi-Fi 3) |
| Filter bar turned red when typing | Means the filter syntax is wrong — must be exact (e.g., `dns` not `DNS`) |
| HTTP test sites not loading | Used background Windows HTTP traffic instead, which still demonstrated the concept |
| Too many packets scrolling, hard to read | Used display filters (dns, http) to isolate specific protocol traffic |
| Capture filter vs display filter confusion | Capture filters limit what is recorded; display filters filter what is shown after capture |

---

## What I Learned

- Network traffic is constant even when a user is not actively doing anything
- Many background services (Windows, Google) communicate over the network silently
- Unencrypted HTTP traffic exposes the full content of requests to anyone on the same network
- Display filters in Wireshark are essential for making sense of large packet captures
- Tools like Wireshark are fundamental to real-world network security monitoring and forensics
