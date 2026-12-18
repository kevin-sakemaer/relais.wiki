# Welcome to the Relais User Guide

**Relais** is a private, decentralized messaging, encrypted voice and 1-to-1 video calling, and live location-sharing app built on the **Reticulum Network Stack** (**RNS `1.6.2`**, **LXMF `1.3.2`**, **LXST `0.6.2`**). It requires **no phone number, no email address, no user account, and no central server**. Your identity is a cryptographic Ed25519 + X25519 keypair stored strictly inside your device's encrypted vault.

This wiki documents **every screen, button, badge, dialog, and setting** in Relais (`v0.5.x`), illustrated side-by-side with real captures from an **Android Phone** (Dark Theme, compact single-pane layout) and an **Android Tablet** (Light Theme, 3- and 4-pane adaptive split layout).

---

## Visual Tour: Phone vs. Tablet

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Compact · Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (4-Pane Split · Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/04-chats-list.png" alt="Relais Android Phone Chats List in Dark Theme" width="260"><br>
      <sub>Single-pane master view with Top Bar, Connectivity Pill, Bottom Navigation Bar (Messages / Calls), and Compose FAB</sub>
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/16-contact-profile.png" alt="Relais Android Tablet 4-Pane Workspace in Light Theme" width="540"><br>
      <sub>4-pane desktop-class workspace: Navigation Rail · Chats List · Active Conversation · Contact Inspector</sub>
    </td>
  </tr>
</table>

---

## Complete Documentation Index

| Section | Guide | What You Will Learn |
| :--- | :--- | :--- |
| **1. First Launch** | [Getting Started & Onboarding](Getting-Started-and-Onboarding) | Creating your cryptographic identity, dice name generator, restoring a `.relaisbackup` archive, and Android permissions walkthrough |
| **2. App Shell** | [Interface & Adaptive Navigation](Interface-and-Adaptive-Navigation) | Compact vs. Split layouts, connectivity status pill colors, logo pulse, offline Bluetooth banner, conversation search, and row indicators |
| **3. Peers & QR** | [Contacts & QR Codes](Contacts-and-QR-Codes) | Starting chats, adding peers by hash or QR card, scanning QR codes, verifying key fingerprints, and introducing two contacts |
| **4. Chatting** | [Messaging & Conversations](Messaging-and-Conversations) | Conversation header (Voice & Video buttons), inline call history, day dividers & sticky date pill, LXMF attachments (photos, videos, files up to 8 MB, voice notes), swipe-to-reply, reactions, Message Info, and Note to Self |
| **5. Groups & Cleanup** | [Groups & Organization](Groups-and-Organization) | Creating groups, multi-peer delivery, managing members/invites, pinning, muting, archiving, deleting, and browsing Archived Chats |
| **6. Voice, Video & PTT** | [Voice & Video Calls](Voice-Calls-and-Walkie-Talkie) | Encrypted voice calls, 1-to-1 encrypted video calls (H.264/VP8, adaptive up to 720p, strict audio priority, LoRa/BLE guard, self-healing recovery), Walkie-Talkie (Hold-to-Talk), Opus profiles (`MQ`/`HQ`/`SHQ`/`LL`), call history, and active-call banners |
| **7. Maps & Telemetry** | [Location, Maps & Telemetry](Location-Maps-and-Telemetry) | One-time location pins vs. timed live sharing, interactive MapLibre track replay, battery/altitude/speed, and device telemetry sensors |
| **8. Media Vault** | [Media, Files & Shared Gallery](Media-Files-and-Shared-Gallery) | Per-conversation encrypted Shared Media gallery (`Photos & Videos`, `Audio`, `Files`), pinch-to-zoom lightbox, and export actions |
| **9. Safety** | [Privacy, Requests & Security](Privacy-Requests-and-Security) | Default-closed privacy model, read receipts, typing indicators, unknown callers/messages, and reviewing Message Requests |
| **10. Preferences** | [Settings, Appearance, Backup & Sharing](Settings-Appearance-Backup-and-Sharing) | Theme & accent palette, Background Reliability, encrypted `.relaisbackup` creation, and peer-to-peer APK sharing |
| **11. Mesh & Radio** | [Network & Advanced Tools](Network-and-Advanced) | AutoInterface (LAN/Wi-Fi), TCP relays, BLE & LoRa RNode, Propagation nodes, Network Announces, Call Audio test, NomadNet browser, Technical Identity |
| **12. Desktop** | [Desktop Client Guide](Desktop-Client-Guide) | Running Relais on Linux, macOS, and Windows: pointer/hover ergonomics, context menus, OS keyring, JavaSound, VP8 video (`libvpx` + `openpnp-capture`), and OpenStreetMap tiles |
| **13. Ecosystem** | [Interoperability & FAQ](Interoperability-and-FAQ) | Talking with Sideband, Columba, MeshChat & NomadNet, LXMF extension fields (`0x5201`-`0x5206`), video channel messages (`0x5210`-`0x5212`), troubleshooting, and FAQ |

---

## Platform & Layout Comparison

| Capability | Android Phone (`< 840dp`) | Android Tablet (`>= 840dp` / `>= 1100dp`) | Desktop (Linux · macOS · Windows) |
| :--- | :--- | :--- | :--- |
| **Navigation Chrome** | Top App Bar + Bottom Navigation Bar | Left Navigation Rail (`80dp`) | Left Navigation Rail (`80dp`) |
| **Simultaneous Panes** | 1 pane at a time | 2 panes (`840–1099dp`) or 3–4 panes (`>= 1100dp`) | Up to 4 panes (Rail · List · Chat · Inspector) |
| **Side Inspector** | Replaces current screen | Side-by-side (`1100dp+`) or replaces detail (`840–1099dp`) | 4th side pane on wide windows |
| **Active Call View** | Dedicated Call Activity | Embedded Call Pane + Return-to-Call green banner | Embedded Call Pane + Return-to-Call green banner |
| **Maps Renderer** | MapLibre vector/raster tiles | MapLibre vector/raster tiles | OpenStreetMap tiles |
| **Encrypted Storage** | Android Keystore + SQLite + `RELVAULT1` | Android Keystore + SQLite + `RELVAULT1` | OS Keyring + SQLite + `RELVAULT1` |
| **Radios & Links** | LAN/Wi-Fi, TCP, BLE, LoRa RNode (USB/BT) | LAN/Wi-Fi, TCP, BLE, LoRa RNode (USB/BT) | LAN/Wi-Fi, TCP, BLE (where supported), LoRa RNode (Serial) |

> [!NOTE]
> All screenshots in this documentation use synthetic local identities and demo coordinates. No personal Reticulum destination hashes, live IP addresses, or private user data appear anywhere in this guide.
