# Getting Started & Onboarding

When you launch Relais for the first time, there is no sign-up form, SMS verification, or cloud sync. Instead, Relais creates (or restores) a local cryptographic identity stored exclusively in your device's encrypted vault, then walks you through the Android permissions needed for background mesh networking, calls, and optional location sharing.

---

## 1. Welcome & Identity Creation

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/01-onboarding-welcome.png" alt="Relais Welcome and Identity Creation on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/01-onboarding-welcome.png" alt="Relais Welcome and Identity Creation on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Element | Purpose & Behavior |
| :--- | :--- |
| **Relais Brand Header** | Shows the glowing wave logo, app name (**Relais**), and value proposition (*Private messaging, without a central server*). On tablets and desktop (`>= 600dp`), the entire flow sits inside a centered card (`maxWidth 480dp`) rather than stretching edge-to-edge. |
| **Display Name Field** | Pre-filled with a generated friendly name. You can type any nickname you want; this name is broadcast in Reticulum announces so peers recognize you. |
| **Dice Button (`Generate random name`)** | Inside the right end of the display name field. Tapping it rolls a new random two-word nickname without touching your keys. |
| **Identity Notice** | Explains that your Ed25519/X25519 keypair stays on this device with zero phone number or account required. |
| **Continue Button** | Generates your new identity, opens your encrypted SQLite database and `RELVAULT1` attachment vault, and advances to the Guided Permissions step. |
| **Restore an encrypted backup** | Outlined secondary action at the bottom. Opens the encrypted `.relaisbackup` restore flow instead of creating a new identity (see Section 2 below). |

> [!TIP]
> You can change your public **Display Name** at any time later from [Settings](Settings-Appearance-Backup-and-Sharing). Changing your name does not change your cryptographic Reticulum destination hash.

---

## 2. Restoring an Encrypted Backup

If you already used Relais on another device (or exported a `.relaisbackup` before reinstalling), tap **Restore an encrypted backup** on the welcome screen instead of **Continue**.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/02-onboarding-restore.png" alt="Restore Encrypted Backup on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/02-onboarding-restore.png" alt="Restore Encrypted Backup on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Element | Purpose & Behavior |
| :--- | :--- |
| **Top Back Arrow (`←`)** | Cancels restoration and returns cleanly to the identity creation welcome screen. |
| **Choose backup file button** | Opens the system file picker to select a `.relaisbackup` (`RELBAK1`) file. Once selected, the filename and size badge appear on screen. |
| **Passphrase Field + Visibility Toggle (`👁`)** | Enter the passphrase used when exporting the backup. The password stays hidden by default unless you toggle visibility. |
| **Restore identity & messages button** | Remains disabled until both a `.relaisbackup` file is loaded and a non-empty passphrase is entered. Verifies integrity via authenticated encryption, restores your keys, contacts, conversations, groups, and vaulted media, and finishes onboarding. |

> [!IMPORTANT]
> **Passphrase loss cannot be recovered.** Relais backups use strong key derivation and authenticated encryption (`RELBAK1`). Neither Relais nor any server holds a copy of your key or passphrase.

---

## 3. Guided Permissions Setup

After creating an identity, Relais inspects the device's Android OS version and existing grants, and builds a step-by-step checklist containing **only the permissions still needed on your device**.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/03-onboarding-permissions.png" alt="Guided Permissions Setup on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/03-onboarding-permissions.png" alt="Guided Permissions Setup on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Element | Purpose & Behavior |
| :--- | :--- |
| **Progress Counter (`Permission X of Y`)** | Tracks how many guided steps remain. Note that **Background location** only unlocks *after* foreground **Location** is granted, so total steps update dynamically as permissions are granted. |
| **Permission Card & Icon** | Explains in plain language *why* Relais asks for this capability (for example, *Notifications* so incoming messages and voice calls wake you even when the screen is off). |
| **Allow / Enable / Open Settings Primary Button** | Launches the native Android permission dialog or the exact Android System Settings screen for special permissions (such as Battery Optimization exemption or Full-Screen Calls). |
| **Skip for now / Do this later** | Skips the current step (or exits setup immediately) without blocking you from using the app. You can grant skipped permissions anytime via **Settings → Background Reliability** or when triggering a feature (e.g., tapping the microphone or camera). |

### Full List of Guided Permissions by OS Version

| Step | Feature Enabled | When It Appears |
| :--- | :--- | :--- |
| **Notifications** | Incoming message alerts & incoming call ringers | Android 13+ (API 33+) when `POST_NOTIFICATIONS` is not granted |
| **Microphone** | Voice notes & LXST encrypted voice/walkie-talkie calls | Whenever `RECORD_AUDIO` is not granted |
| **Camera** | Scanning QR contact cards & snapping photos in-chat | Whenever `CAMERA` is not granted |
| **Nearby Bluetooth Devices** | Off-grid BLE mesh discovery & LoRa RNode Bluetooth pairing | Android 12+ (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADVERTISE`) |
| **Location** | Sharing location pins, viewing maps, and BLE scanning (older Android) | Whenever fine/coarse location is not granted |
| **Background Location** | Continuous live location sharing while the screen is off | Only if foreground Location is already granted and Background Location is missing |
| **Background Reliability (Unrestricted Battery)** | Prevents Android Doze from killing the foreground Reticulum node service | Whenever battery optimization exemption is not yet enabled |
| **Full-Screen Incoming Calls** | Displays the lock-screen incoming call screen like a native phone call | Android 14+ (API 34+) if special intent permission is revoked |
| **Display Over Other Apps** | Required on some vendor ROMs (MIUI, HyperOS, ColorOS) to launch incoming call UI reliably | Offered when background launch restriction detection applies |

---

**Next**: [Interface & Adaptive Navigation →](Interface-and-Adaptive-Navigation)
