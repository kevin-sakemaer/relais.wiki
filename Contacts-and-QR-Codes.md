# Contacts & QR Codes

Because Relais has no central directory or phonebook upload, contacts are identified by their **16-byte (32-hex-character) Reticulum LXMF destination hash** and optional display name. You can add contacts manually by hash, from local Network Announces, by receiving a shared Contact Card inside a chat, or by exchanging QR codes.

---

## 1. Contacts Picker & Adding a Peer

Tap the **New Chat FAB** on the Chats screen to open the Contacts Picker.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/08-contacts-picker.png" alt="Contacts Picker on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/08-contacts-picker.png" alt="Contacts Picker on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Element | Purpose & Behavior |
| :--- | :--- |
| **Add Contact Card / Action** | Lets you paste or type a 32-hex LXMF destination hash (plus optional alias), or jump straight to QR code scanning. |
| **New Group Entry** | Quick shortcut to create a multi-peer group conversation ([Groups & Organization](Groups-and-Organization)). |
| **Note to Self Entry** | Opens your private encrypted personal scratchpad ([Messaging & Conversations](Messaging-and-Conversations#note-to-self)). |
| **Contacts List & Search** | Filterable list of saved contacts with avatars, verification shields, and destination hash previews. Tapping any contact immediately opens or resumes their 1:1 conversation. |

---

## 2. QR Code Exchange (`My QR Code` & `Scan QR`)

The fastest and safest way to add someone in person is exchanging QR codes. Relais embeds a compact binary/URI payload containing your LXMF destination hash, display name, and public key verification data so you can verify a peer's identity in one scan.

### My QR Code Tab

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/09-qr-my-code.png" alt="My QR Code Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/09-qr-my-code.png" alt="My QR Code Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Scan QR Tab

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/10-qr-scan.png" alt="Scan QR Code Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/10-qr-scan.png" alt="Scan QR Code Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

### QR Screen Elements

| Element | Purpose & Behavior |
| :--- | :--- |
| **Segmented Tab Switcher (`My QR Code` / `Scan QR`)** | Toggles between presenting your own QR card and opening the scanner / image importer. |
| **High-Contrast QR Matrix Card** | Renders your identity QR code cleanly in both Light and Dark themes for reliable camera scanning. |
| **Display Name & Destination Hash** | Displayed underneath the QR matrix along with a **Copy** button to copy your `relais://` or hex address, plus **Share** to send your address via another channel. |
| **Camera Viewfinder (`Scan QR`)** | On Android, uses CameraX + ML-free pure-Kotlin QR decoding to scan another phone/screen continuously without sending anything off-device. |
| **Import QR from Image / Paste Link** | Useful on Desktop or when someone sends you a QR screenshot or `relais://` text link remotely. |
| **Verification Outcome** | Scanning a contact automatically adds them (if new), saves their display name, marks them trusted, and can mark their cryptographic key as **Verified**. |

---

## 3. Contact Profile & Verification Inspector

Tap a contact's header inside any 1:1 conversation to open their **Contact Profile**. On **Android Tablet (`>= 1100dp`)** and **Desktop**, this opens cleanly in the **4th Side Inspector Pane** while keeping your chat list and conversation visible.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet 4-Pane Inspector (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/16-contact-profile.png" alt="Contact Profile on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/16-contact-profile.png" alt="Contact Profile 4th Pane Inspector on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Profile Sections & Actions

| Section / Control | Purpose & Behavior |
| :--- | :--- |
| **Identity Header & Verification Badge** | Displays contact avatar, editable nickname, destination hash, and verified status shield. |
| **Quick Action Row** | Icon buttons for **Mute / Unmute Notifications**, **Shared Media** gallery, **View Location / Telemetry** (when telemetry samples exist), and **Introduce Contact**. Voice and video calls are started directly from the conversation header. |
| **Nickname / Alias Editor** | Customize how this contact is named locally without altering their own self-announced name. |
| **Verify Key Fingerprint** | Displays the peer's public key fingerprint. Confirm out-of-band (or via QR scan) and toggle **Verified** to pin confidence against impersonation. |
| **Per-Contact Privacy Overrides** | Toggle **Disappearing / Ephemeral Preferences**, **Location Sharing** status, or **Block Contact** to silently ignore messages and calls from this destination. |
| **Shared Media Summary** | Shortcut card jumping straight into [Media, Files & Shared Gallery](Media-Files-and-Shared-Gallery). |

---

## 4. Introducing Two Contacts

Because Reticulum does not have a global phonebook lookup, two contacts who only talk to *you* can be connected securely using **Introduce Contact** (`0x5202` contact card exchange).

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/17-contact-introduce.png" alt="Introduce Contact Picker on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/17-contact-introduce.png" alt="Introduce Contact Picker on Android Tablet" width="540">
    </td>
  </tr>
</table>

1. Open Contact A's profile and tap **Introduce**.
2. Choose Contact B from the introduction picker.
3. Relais delivers an interactive Contact Card message (`0x5202`) containing Contact B's name and verified destination hash so Contact A can add them in one tap — without sharing anyone's address publicly.

---

**Next**: [Messaging & Conversations →](Messaging-and-Conversations)
