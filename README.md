<div align="center">

# LConX PC Controller `v2.0.0`

**Ultra-low-latency wireless PC control suite uniting Android and Windows over encrypted local Wi-Fi (TLS 1.3) and Bluetooth—with zero cloud dependency.**

[![Version](https://img.shields.io/badge/Release-v2.0.0-0084FF?style=for-the-badge)](https://github.com/satyajitpratihar07/LConX/releases/tag/v2.0.0)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0078D4?style=for-the-badge&logo=windows)](https://github.com/satyajitpratihar07/LConX/releases/download/v2.0.0/LConX.v2.0.0.exe)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20APK-10B981?style=for-the-badge&logo=android)](https://github.com/satyajitpratihar07/LConX/releases/download/v2.0.0/LconX.v2.0.0.apk)
[![Website](https://img.shields.io/badge/Live%20Portal-lconx.web.app-0F172A?style=for-the-badge)](https://lconx.web.app)

[Official Website](https://lconx.web.app) · [Download Windows (.exe)](https://github.com/satyajitpratihar07/LConX/releases/download/v2.0.0/LConX.v2.0.0.exe) · [Download Android (.apk)](https://github.com/satyajitpratihar07/LConX/releases/download/v2.0.0/LconX.v2.0.0.apk) · [Creator Portfolio](https://satyajitpratihar.web.app)

</div>

---
<img width="1845" height="971" alt="image" src="https://github.com/user-attachments/assets/cb10b9f9-6579-4e86-b13e-b37b680ade1e" />
<img width="1853" height="963" alt="image" src="https://github.com/user-attachments/assets/380529a2-04b3-41b0-b062-c6f4d61ca36e" />
<img width="771" height="1600" alt="WhatsApp Image 2026-12-03 at 12 58 47 PM" src="https://github.com/user-attachments/assets/29aeef7a-91ce-43ca-bd73-ff867651bcbe" />
<img width="771" height="1600" alt="image" src="https://github.com/user-attachments/assets/37eb1840-efc3-4978-bc59-59a5c5396caa" />
<img width="771" height="1600" alt="image" src="https://github.com/user-attachments/assets/3226865f-2ce5-424b-8f64-eef4ce7858f6" />

## Table of Contents

1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Connection & Auto-Discovery Flow](#connection--auto-discovery-flow)
4. [Security & Authentication Handshake](#security--authentication-handshake)
5. [Public & Private Wi-Fi Resilience](#public--private-wi-fi-resilience)
6. [Complete Feature Suite](#complete-feature-suite)
7. [Visual Engine & Reactive UI](#visual-engine--reactive-ui)
8. [Mobile App Navigation Flow](#mobile-app-navigation-flow)
9. [Installation & Mandatory Setup](#installation--mandatory-setup)
10. [Official Downloads & Checksums](#official-downloads--checksums)
11. [Network Ports & Protocol Summary](#network-ports--protocol-summary)
12. [Creator & Links](#creator--links)

---

## Overview

**LConX** turns your Android phone into a responsive wireless Windows controller—combining a precision touchpad, floating overlay mouse pad, live keyboard, 2K screen mirror, customizable gamepad and steering cockpit, 24 quick-launch app shortcuts, media/volume mixer, window manager, macro runner, real-time clipboard sync, and PC power/telemetry monitor into one encrypted local suite.

### Why LConX?

- **Zero Cloud Relay:** All input, screen frames, clipboard data, and telemetry stay strictly on your local router, mobile hotspot, or Bluetooth link.
- **Public & Private Wi-Fi Ready (`v2.0.0`):** Multi-IP QR payloads, local mDNS discovery, TLS-pinned subnet probing, and automatic Public/Private/Domain Windows Firewall rules.
- **Multi-Device Host:** Up to **5 Android controllers** can connect simultaneously to a single Windows PC host without port conflicts.
- **Dual Transport:** Seamless switching across **Wi-Fi (WSS + UDP Fast-Path)** and **Bluetooth RFCOMM**.
- **Hardware-Pinned Security:** ECDSA TLS 1.3 certificate fingerprint pinning, cryptographic QR pairing nonces, and optional Argon2id host PIN protection.

---

## System Architecture

LConX splits cleanly into a **Windows Host Engine** (`LConXHost.exe` built with Python/PySide6 + native Win32/DXGI APIs) and an **Android Controller App** (`LconX.v2.0.0.apk` built with Kotlin + Jetpack Compose).

```mermaid
flowchart LR
    subgraph Android["Android Client (Kotlin + Jetpack Compose)"]
        A_UI["Interactive UI<br/>Touchpad · Keyboard · Gamepad · Screen"]
        A_Theme["Reactive Theme Engine<br/>LightTunnel · GhostFibers · GradientASCII"]
        A_Net["NetworkManager & ConnectionManager<br/>Multi-IP · mDNS · /24 TLS Probe"]
        A_Sec["PairingManager & Cert Pinning<br/>SHA-256 Fingerprint · PIN Auth"]
        A_UI --> A_Net
        A_Theme --> A_UI
        A_Net --> A_Sec
    end

    subgraph Transport["Encrypted Local Transports"]
        T_WSS["Wi-Fi TLS 1.3 WebSocket<br/>Port 8765 (TCP)"]
        T_UDP["UDP Fast-Path<br/>Low-Latency Pointer & Input"]
        T_MDNS["Local mDNS Discovery<br/>UDP Port 5353"]
        T_BT["Bluetooth RFCOMM<br/>UUID 9a6f4c10-...-7e1b8f0a4d22"]
    end

    subgraph Windows["Windows Host Engine (LConXHost.exe)"]
        W_Srv["TransportManager & SessionManager<br/>Max 5 Concurrent Clients"]
        W_Sec["CertificateManager & PinManager<br/>ECDSA TLS · Argon2id PIN"]
        W_Bus["EventBus & Toast Popup Service"]
        W_Ctrl["Native Controllers<br/>Mouse · Keyboard · DXGI Screen · Audio<br/>Windows · Apps · Macros · Clipboard · Power"]
        W_Srv --> W_Sec
        W_Srv --> W_Bus
        W_Bus --> W_Ctrl
    end

    A_Sec <-->|"Commands, Telemetry & 2K Frames"| T_WSS
    A_Net <-->|"High-Hz Cursor / Gamepad"| T_UDP
    A_Net <-->|"Host Resolution"| T_MDNS
    A_Net <-->|"Fallback / Offline Link"| T_BT

    T_WSS <--> W_Srv
    T_UDP <--> W_Srv
    T_MDNS <--> W_Srv
    T_BT <--> W_Srv
```

---

## Connection & Auto-Discovery Flow

When the mobile app opens or attempts to reconnect, it automatically resolves the Windows host across changing router/hotspot IPs without forcing repeated QR scans whenever possible:

```mermaid
flowchart TD
    Start(["Open LConX Android App"]) --> HasSaved{"Saved Host<br/>Profile Exists?"}
    HasSaved -- "No" --> ScanQR["Scan QR Code from Windows Host<br/>(Primary IP, Alt LAN IPs, Port 8765, Cert Fingerprint, Nonce)"]
    ScanQR --> BuildCandidates

    HasSaved -- "Yes" --> BuildCandidates["Build Ordered Candidate IP List<br/>1. Primary Saved IP<br/>2. Alternate LAN IPs from QR<br/>3. Live mDNS Resolved IP<br/>4. Same-Subnet /24 TLS-Pinned Probe"]

    BuildCandidates --> ConnectWSS["Attempt TLS 1.3 WebSocket<br/>Verify Pinned SHA-256 Certificate"]
    ConnectWSS --> ConnectedOK{"TLS + Auth<br/>Succeeded?"}

    ConnectedOK -- "Yes" --> LiveSession["Session Connected<br/>Blue Animated Background + Live Latency Badge"]
    ConnectedOK -- "No" --> CheckBT{"Bluetooth<br/>Enabled?"}

    CheckBT -- "Yes" --> TryBT["Attempt Bluetooth RFCOMM Fallback"]
    TryBT --> BT_OK{"BT Connected?"}
    BT_OK -- "Yes" --> LiveSession
    BT_OK -- "No" --> DisconnectedState

    CheckBT -- "No" --> DisconnectedState["Disconnected State<br/>Red Animated Background + Retry / Re-Pair Prompt"]
    LiveSession --> Heartbeat{"Heartbeat Active?<br/>(6s Timeout)"}
    Heartbeat -- "Yes" --> LiveSession
    Heartbeat -- "Lost" --> DisconnectedState
```

---

## Security & Authentication Handshake

Every Wi-Fi session enforces **certificate pinning** + **host authorization** before any mouse, keyboard, or screen command is accepted:

```mermaid
sequenceDiagram
    autonumber
    participant Phone as Android App
    participant Host as Windows LConXHost (:8765)

    Note over Host: Generates self-signed ECDSA TLS cert<br/>+ QR payload with IP list, fingerprint & nonce
    Phone->>Host: TLS 1.3 ClientHello (WSS :8765)
    Host-->>Phone: Server Certificate (ECDSA)
    Note over Phone: Verifies SHA-256 cert fingerprint<br/>matches pinned host identity
    Phone->>Host: Auth Request (device_id, device_name, qr_nonce / session_token)

    alt Host PIN Policy Enabled
        Host-->>Phone: CHALLENGE_PIN_REQUIRED
        Phone->>Host: Submit 4-8 Digit Pairing PIN
        Note over Host: Verifies PIN against Argon2id hash
    end

    Host-->>Phone: AUTH_OK (session_token, host_name, capabilities)
    loop Every 500ms (Heartbeat)
        Phone->>Host: PING (timestamp)
        Host-->>Phone: PONG (RTT ms + CPU/RAM/Battery telemetry)
    end
```

---

## Public & Private Wi-Fi Resilience

Public Wi-Fi networks, college/office routers, and mobile hotspots assign different subnets and often switch Windows network profiles from **Private** to **Public** (which blocks inbound traffic under default Windows Defender rules). LConX `v2.0.0` solves this automatically:

```mermaid
flowchart LR
    subgraph WindowsSide["Windows Host Safeguards"]
        FW["Installer & Host Firewall Rules<br/>TCP 8765 · UDP 8765 · UDP 5353<br/>Allowed on Public, Private & Domain"]
        MultiIP["Multi-NIC IP Discovery<br/>Enumerates Wi-Fi, Hotspot & Ethernet IPs"]
        MDNS_Ad["mDNS Service Broadcast<br/>_lconx._tcp.local."]
    end

    subgraph MobileSide["Android Discovery Safeguards"]
        QR_Multi["Multi-IP QR Parsing<br/>Stores all active host adapters"]
        Probe["TLS-Pinned /24 Subnet Probe<br/>Finds host if DHCP changed last octet"]
        Reconnect["Zero-Config Auto-Reconnect<br/>Remembers trusted cert fingerprint"]
    end

    FW --> MultiIP --> MDNS_Ad
    QR_Multi --> Probe --> Reconnect
    MDNS_Ad -.->|"Discovers current IP"| Reconnect
```

---

## Complete Feature Suite

| Module | Windows Component | Android Component | Capabilities |
| :--- | :--- | :--- | :--- |
| **Precision Touchpad** | `mouse_controller.py` | `mouse` | 120Hz relative movement, tap-to-click, right/middle click, two-finger scroll, drag lock, adjustable pointer speed (`0.5x` default on mobile) |
| **Floating Mouse Pad** | `mouse_controller.py` | `FloatingMouseOverlay` | System-level floating trackpad (`250×210 dp` default), customizable X/Y position & size, side-button volume integration |
| **Live & Custom Keyboard** | `keyboard_controller.py` | `keyboard` | Full text input, Windows Virtual-Key (VK) mapping, modifier combos, customizable button shapes/colors/layouts |
| **2K Screen Mirroring** | `screen_stream_controller.py` | `screen` | High-FPS desktop capture (`dxcam` / `mss` + PyAV) streamed to mobile with low-latency decoding |
| **Gamepad & Steering** | `keyboard_controller.py` / `mouse_controller.py` | `gaming` | Dual mode: **Button Gamepad** and **Steering Wheel Cockpit** (custom wheel/thumbstick colors, arrow & key bindings) |
| **24 Quick Apps** | `application_controller.py` | `applications` (`QuickAppCatalog`) | Instant launch or focus for 24 curated apps (YouTube, Chrome, VS Code, Spotify, Discord, etc.) with HTTPS fallback URLs |
| **Window Manager** | `window_controller.py` | `windows` | Lists active desktop windows (filtering out system/File Explorer clutter) to focus, minimize, maximize, or close |
| **Media & Volume** | `media_controller.py` / `volume_controller.py` | `media` | Master volume slider, mute toggle, play/pause, next/previous track |
| **System Power & Monitor** | `system_controller.py` | `system` / `diagnostics` | Lock PC, Sleep, Restart, Shutdown + live concentric **CPU / RAM / Battery** telemetry ring widget |
| **Clipboard & Macros** | `clipboard_controller.py` / `macro_controller.py` | `clipboard` / `macros` | Real-time bidirectional clipboard sync + multi-action programmable macro workflows |
| **Multi-User & Popups** | `session_manager.py` / `mobile_screen_popup.py` | `devices` | Up to 5 simultaneous connected devices with desktop toast notifications (`5s` auto-dismiss) |

---

## Visual Engine & Reactive UI

LConX delivers synchronized visual animations across Windows, Android, and Web:

1. **Cosmic `LightTunnel` Launch Screen:**
   - Interactive tunnel animation on launch with radial pulses, vortex bend, inward/outward flow, and click-surge shockwaves.
2. **State-Reactive Animated Backgrounds (Android):**
   - **Day Mode (`GradientASCIIDayBackground`):** OKLab-interpolated horizon wave + live ASCII matrix.
   - **Night Mode (`GhostFibersDarkBackground`):** Layered glowing ribbon fibers + nebula aura.
   - **Live Connection Feedback:** Both Day and Night backgrounds stay **Blue** while connected to your PC and smoothly morph (`650ms` transition) into **Red** when disconnected—preserving the exact same animation motion.
3. **Crystal Neon Hero Controller (`LConXHeroControllerCard`):**
   - High-resolution background-removed crystal neon controller centerpiece (`1478×1036` WebP) with 3D levitation, synced floor reflection, counter-rotating cyber orbital arcs, bokeh particles, and calibrated hardware LED overlays over the Xbox orb, thumbsticks, D-Pad, and `Y → B → A → X` jewels.

---

## Mobile App Navigation Flow

```mermaid
stateDiagram-v2
    [*] --> LightTunnelSplash: App Launch
    LightTunnelSplash --> PairingScreen: Tap Continue (Not Paired)
    LightTunnelSplash --> HomeTab: Tap Continue (Saved Host)

    state "Authenticated / Main App" as Main {
        HomeTab --> TouchpadScreen: Touchpad Card
        HomeTab --> KeyboardScreen: Keyboard Card
        HomeTab --> GamingCockpit: Hero Controller / Launch Pad
        HomeTab --> QuickAppsPad: Center FAB / Launch Pad
        HomeTab --> WindowsTab: Bottom Nav (Windows)
        HomeTab --> MonitorsTab: Bottom Nav (Monitors / 2K Mirror)
        HomeTab --> SettingsTab: Bottom Nav (Settings)
        HomeTab --> SystemActions: Lock PC / Media & Vol / Macros
    }

    PairingScreen --> PinPrompt: Host Requires PIN
    PinPrompt --> HomeTab: PIN Verified
    PairingScreen --> HomeTab: QR Scan Authorized
```

---

## Installation & Mandatory Setup

### 1. Windows Host (`LConX.v2.0.0.exe`)

1. Download **`LConX.v2.0.0.exe`** and run the Setup Wizard (installs cleanly to `%LOCALAPPDATA%\Programs\LConX` with optional Desktop & Startup shortcuts).
2. Open **LConX Host** on your Windows 10/11 PC connected to your Wi-Fi router or hotspot.
3. In **Network Settings**, enable **both** checkboxes:
   - Wi-Fi TLS WebSocket Server
   - Local mDNS Discovery  
   Click **Apply**.
4. In **Security Center**, enable **both** toggles and click **Regenerate Host TLS Certificate**.

### 2. Android App (`LconX.v2.0.0.apk`)

1. Download **`LconX.v2.0.0.apk`** on Android 8.0+ and allow installation from your browser/files app.
2. Open **LConX** → tap **Continue** → scan the fresh QR code displayed on your Windows Host.
3. Enter your 4–8 digit Host PIN if enabled in Security Center.
4. Future launches auto-reconnect cleanly whenever both devices share the same Wi-Fi network or hotspot.

---

## Official Downloads & Checksums

| Platform | Version | File Name | Size | SHA-256 Checksum | Download |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Windows 10/11 (64-bit)** | `v2.0.0` | `LConX.v2.0.0.exe` | `382.8 MB` (`401,377,613 B`) | `6701bafda65f4af3106f3a640d894b3fae5d517da4be6429e73744abaad4b921` | [Download `.exe`](https://github.com/satyajitpratihar07/LConX/releases/download/v2.0.0/LConX.v2.0.0.exe) |
| **Android 8.0+** | `v2.0.0` | `LconX.v2.0.0.apk` | `45.6 MB` (`47,784,169 B`) | `ae22d9f4ea9f86eb9ab7d2005adac23755c4deb41f86d79a23eb567a7651a70d` | [Download `.apk`](https://github.com/satyajitpratihar07/LConX/releases/download/v2.0.0/LconX.v2.0.0.apk) |
| Windows Legacy | `v1.0.0` | `LConXSetup.exe` | `382.7 MB` (`401,308,269 B`) | `5f328fc03b54c558d62b4eef93d85954576610c609df3ebf077cd7336a3f1b60` | [Legacy `.exe`](https://github.com/satyajitpratihar07/LConX/releases/download/v1.0.0/LConXSetup.exe) |
| Android Legacy | `v1.0.0` | `LConX.apk` | `45.0 MB` (`47,155,743 B`) | `e44ce36f3fb2d733c1e21051ef37e47aabf5a2773122515fd1478442b4f4b288` | [Legacy `.apk`](https://github.com/satyajitpratihar07/LConX/releases/download/v1.0.0/LConX.apk) |

---

## Network Ports & Protocol Summary

| Channel | Protocol | Port / ID | Purpose |
| :--- | :--- | :--- | :--- |
| Primary Control & Telemetry | `WSS` (TLS 1.3 + ECDSA Pinning) | `TCP 8765` | Auth, QR pairing, keyboard, macros, clipboard, 2K mirror, telemetry |
| Low-Latency Input Fast-Path | `UDP` | `UDP 8765` | High-frequency pointer deltas & gamepad axis updates |
| Local Host Discovery | `mDNS` (Zeroconf) | `UDP 5353` | Automatic host IP resolution on local LAN (`_lconx._tcp.local.`) |
| Wireless Fallback | `Bluetooth RFCOMM` | `9a6f4c10-6b3e-4d8a-9c52-7e1b8f0a4d22` | Direct peer control without Wi-Fi |

---

## Creator & Links

**Satyajit Pratihar** — Creator & Maintainer

- **Official Download Portal:** [https://lconx.web.app](https://lconx.web.app)
- **GitHub Releases:** [https://github.com/satyajitpratihar07/LConX/releases](https://github.com/satyajitpratihar07/LConX/releases)
- **Developer Portfolio:** [https://satyajitpratihar.web.app](https://satyajitpratihar.web.app)
