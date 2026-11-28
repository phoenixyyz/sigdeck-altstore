<p align="center">
  <img src="icon.png" width="140" alt="SigDeck icon">
</p>

<h1 align="center">SigDeck</h1>

<p align="center">
  <a href="https://github.com/phoenixyyz/sigdeck-altstore/releases/latest"><img alt="Version" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fphoenixyyz.github.io%2Fsigdeck-altstore%2Fsource.json&query=%24.apps%5B0%5D.versions%5B0%5D.version&label=version&color=33ff66&labelColor=111111"></a>
  <img alt="Build" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fphoenixyyz.github.io%2Fsigdeck-altstore%2Fsource.json&query=%24.apps%5B0%5D.versions%5B0%5D.buildVersion&label=build&color=33ff66&labelColor=111111">
  <img alt="iOS" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fphoenixyyz.github.io%2Fsigdeck-altstore%2Fsource.json&query=%24.apps%5B0%5D.versions%5B0%5D.minOSVersion&label=iOS&suffix=%2B&color=33ff66&labelColor=111111">
</p>

An iPhone toolkit for reading sensors and diagnosing networks, with a black console look. No accounts, analytics or ads, and nothing leaves the phone unless you export it.

## Features

| | |
|---|---|
| **Motion** | Accelerometer, gyroscope, attitude, seismograph, spirit level, step counter (floors, pace, cadence), activity type, AirPods motion |
| **Field** | Magnetometer, raw magnetometer, metal detector, compass |
| **Environment** | Barometer (relative and absolute altitude), light meter, proximity |
| **Location** | GPS |
| **Vision** | LiDAR and TrueDepth depth view, camera specs |
| **Audio** | Sound meter with spectrum |
| **Bluetooth** | BLE scanner, radar, signal waterfall |
| **Network** | Network info and throughput, ping, traceroute, latency waterfall, port scan, LAN discovery with device history, IPv6 diagnostics |
| **DNS** | Lookup through a chosen resolver, comparison across 7 public resolvers, DNSSEC validated on the phone |
| **Web** | Website security audit, HTTP header and redirect inspector, TLS certificate inspector, certificate expiry monitor |
| **Utility** | IPv4/IPv6 subnet calculator |
| **System** | CPU, memory, storage, battery, display, audio and device info |

Ping, traceroute and port scan work over IPv4 and IPv6.

### Website audit

Give it a domain and it checks DNS, email (SPF, DMARC, DKIM, MTA-STS), TLS versions and ciphers, the certificate, HTTPS and redirects, security headers, cookies and page content, then scores each area. Every finding comes with its evidence, a confidence level and a suggested fix. Passive mode makes the same requests as a normal visit. Full mode also checks common service ports and leaked files, and is meant for sites you own or have permission to test.

### Also

- A dashboard showing several sensors at once
- CSV recording for live tools
- Reports as PDF, CSV, JSON or text, with optional redaction of addresses and names
- Seven colour themes

The network tools are for networks and systems you own or are allowed to test.

## Install

Add this source in AltStore or SideStore under **Browse → Sources → +**:

```
https://phoenixyyz.github.io/sigdeck-altstore/source.json
```

Then install SigDeck from the source. Updates show up in AltStore when a new version is published.

SigDeck runs fine on a free Apple ID. It has no app extensions, so it only uses one App ID. Free Apple ID installs need refreshing in AltStore every 7 days.

The IPA for each version is also on the [releases page](https://github.com/phoenixyyz/sigdeck-altstore/releases).
