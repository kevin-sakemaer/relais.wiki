# Desktop Client Guide

Relais ships native Desktop builds for **Linux** (`.tar.gz`, `.AppImage`), **macOS** (`.dmg`, experimental unsigned CI build), and **Windows** (`.msi`, experimental unsigned CI build). Because Desktop and Android share the exact same pure-Kotlin domain engine (`:relais-core`, `:reticulum-core`, `:relais-shared`) and Compose Multiplatform UI, every feature - messaging, groups, LXST voice, 1-to-1 encrypted video, walkie-talkie calls, maps, NomadNet browsing, and `.relaisbackup` portability - works seamlessly across desktop and mobile.

---

## 1. 4-Pane Workspace & Mouse / Keyboard Ergonomics

On wide desktop monitors (`>= 1100dp`), Relais automatically activates the **`EXPANDED_SPLIT`** workspace:
1. **Left Navigation Rail (`80dp`)**: Switch instantly between **Messages**, **Calls**, **QR Code**, **Settings**, and **Advanced**.
2. **Master List Pane (`360dp`)**: Searchable conversation/call list with unread badges, pins, mute icons, and connectivity pill.
3. **Active Detail Pane**: Live conversation thread, Embedded Call Pane (with persistent green Return-to-Call banner when browsing elsewhere), or Empty Quick-Start screen.
4. **4th Side Inspector Pane (`360dp`)**: Opens beside the conversation when you view **Contact Profile**, **Group Info**, or **Shared Media**—eliminating context switching.

### Desktop-Specific Ergonomics

- **Hover & Pointer Cursors**: Interactive buttons, rounded pill header controls, message bubbles, chips, and action rows expose native hand pointer cursors and subtle hover highlights.
- **Right-Click Context Menus**: Right-clicking a conversation row opens Pin/Mute/Archive/Delete actions; right-clicking any message bubble opens quick Emoji Reactions, Reply, Copy, Forward, Info, and Delete.
- **Circular Reaction Controls & Clipped Bubble Hover**: Clean desktop visual polish tailored for mouse precision while preserving identical business rules and wire protocols with Android.
- **Desktop File Dialogs**: Clicking **Save / Export** on vaulted images/files or exporting/restoring a `.relaisbackup` opens your OS native file picker.

---

## 2. Desktop Platform Backends

| Subsystem | Desktop Implementation |
| :--- | :--- |
| **Vault & Key Storage** | Protected via your OS native **Keyring** (`libsecret` / Keychain / Credential Manager) + encrypted `RELVAULT1` container. |
| **Database** | Local **JDBC SQLite** matching Android's `RelaisDatabaseSchema`, so `.relaisbackup` archives move freely between Phone, Tablet, and Desktop. |
| **Voice & Video Pipeline** | **JavaSound** capture/playback + Concentus **Opus** (`MQ`, `HQ`, `SHQ`, `LL`) for voice calls and notes; **VP8** encoding/decoding via **`libvpx`** (BSD-3-Clause) and webcam capture via **`openpnp-capture-java`** (MIT) for 1-to-1 encrypted video calls. |
| **Maps & Telemetry** | **OpenStreetMap** tile rendering for one-time location pins, live shared tracks, and sensor inspection. |
| **Packaging Formats** | Linux `.tar.gz` & `.AppImage`, macOS universal/arch `.dmg`, Windows `.msi` installer (all published on [GitHub Releases](https://github.com/kevin-sakemaer/relais/releases)). |

---

## 3. Moving Your Identity Between Phone and Desktop

1. On your Phone or Tablet, open **Settings → Encrypted Backup** and export a passphrase-protected `.relaisbackup` (`RELBAK1`).
2. Transfer that `.relaisbackup` file securely to your computer (USB, LAN, or encrypted drive).
3. On Desktop first launch (or in Settings), select **Restore an encrypted backup** and enter your passphrase.

> [!WARNING]
> Avoid running the **exact same destination hash simultaneously** online on two separate devices connected to the same Reticulum relay, as Reticulum routing tables will alternate paths between the two endpoints. For daily multi-device usage, give your Desktop its own Reticulum identity and keep both as verified contacts—or restore backups when migrating devices.

---

**Next**: [Interoperability & FAQ →](Interoperability-and-FAQ)
