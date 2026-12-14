# Settings, Appearance, Backup & Sharing

Relais keeps everyday preferences approachable in **Settings**, while deeper radio/mesh engineering diagnostics live in **Advanced**.

---

## 1. Main Settings Hub

Open **Settings** from the **Overflow Menu (`⋮`)** on Phone or directly from the lower **Navigation Rail** on Tablet & Desktop.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/31-settings-main.png" alt="Main Settings Hub on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/31-settings-main.png" alt="Main Settings Hub on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Settings Rows Overview

| Row / Section | What It Opens |
| :--- | :--- |
| **Profile / Display Name Card** | Displays your current avatar, editable Display Name, and truncated Reticulum hash + quick copy/QR trigger. |
| **Privacy** | Opens [Privacy Settings](Privacy-Requests-and-Security) (read receipts, typing indicators, unknown callers/messages, blocked contacts). |
| **Background Reliability** | Opens the Android service health & battery-exemption diagnostics page (Section 2). |
| **Notifications & Sounds** | Configure message/call sound alerts, vibration, and notification behavior. |
| **Appearance & Theme** | Opens Theme mode (`System`, `Light`, `Dark`) and accent palette selector (Section 3). |
| **Encrypted Backup** | Opens `.relaisbackup` (`RELBAK1`) export & restore management (Section 4). |
| **Share Relais APK** | Offline peer-to-peer installer sharing over QR + local Wi-Fi HTTP hotspot/LAN (Section 5). |
| **Network & Advanced** | Shortcut to [Network & Advanced Tools](Network-and-Advanced). |
| **About & Version** | Displays current version (`v0.4.0`), Reticulum/LXMF/LXST target protocol versions, and open-source notices. |

---

## 2. Background Reliability (Android)

Because Reticulum runs a peer-to-peer node directly on your phone (with **no Google/Firebase push servers**), Android's aggressive battery savers can suspend background sockets if unrestricted execution is not allowed. **Background Reliability** inspects every OS gate live.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/32-settings-background.png" alt="Background Reliability Check on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/32-settings-background.png" alt="Background Reliability Check on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Health Checks & Controls

| Item | Meaning |
| :--- | :--- |
| **Node Foreground Service (`REMOTE_MESSAGING`)** | Confirms `RelaisNodeService` stays alive across app swipes (`stopWithTask="false"`) and restarts safely on boot. |
| **Unrestricted Battery Usage** | Green check when Android Doze exemption is active; one-tap action to grant exemption if restricted. |
| **Notifications / Full-Screen Calls / Bluetooth** | Live status rows showing missing Android grants with direct **"Enable"** buttons to fix each one. |
| **OEM ROM Guidance** | Helpful guidance for Xiaomi/HyperOS, Oppo/ColorOS, OnePlus, Huawei, or Samsung background autostart restrictions. |

---

## 3. Appearance & Theme

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/33-settings-appearance.png" alt="Appearance Settings on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/33-settings-appearance.png" alt="Appearance Settings on Android Tablet" width="540">
    </td>
  </tr>
</table>

- **Theme Mode**: Switch instantly between **Follow System**, **Light**, and **Dark** across all panes without restarting the node.
- **Accent Palette / Dynamic Color**: Pick from Relais's curated accent themes (or Android Material You dynamic color where supported) and adjust language (`English` / `Français` / `System`).

---

## 4. Encrypted Backup (`RELBAK1`)

Relais stores keys, contacts, conversations, telemetry samples, and vaulted media inside a local encrypted database + `RELVAULT1` container. Use **Encrypted Backup** regularly—especially before switching phones or reinstalling.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/34-settings-backup.png" alt="Encrypted Backup Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/34-settings-backup.png" alt="Encrypted Backup Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

### What a `.relaisbackup` Contains

- Your cryptographic **Reticulum Identity** (`Ed25519` + `X25519` keypairs) so contacts keep reaching the exact same destination hash on your new device.
- **Contacts, Verification States, Groups, Messages, Call History, and Location Telemetry**.
- **Vaulted Attachments** (`RELVAULT1` media, voice notes, and files) — optionally toggled or included cleanly in a single portable encrypted archive.
- Protected by a user-chosen strong **Passphrase** (`RELBAK1` authenticated encryption).

---

## 5. Share Relais APK (Offline Peer-to-Peer Distribution)

When operating off-grid without Google Play or internet access, Relais lets you hand the signed Android installer directly to a friend nearby.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/35-settings-share-apk.png" alt="Offline APK Sharing Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/35-settings-share-apk.png" alt="Offline APK Sharing Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Two Sharing Methods

1. **System Share / Bluetooth (`Share APK File`)**: Exports the installed Relais APK via Android's native share sheet (Nearby Share / Quick Share, Bluetooth, USB, or local messaging).
2. **Local Wi-Fi / Hotspot Download Server**: Starts a temporary local HTTP server on your device's hotspot/LAN IP and displays a scannable **QR Code**. Your friend simply points their phone camera at the QR code to download and install the exact APK offline.

---

**Next**: [Network & Advanced Tools →](Network-and-Advanced)
