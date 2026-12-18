# Interoperability & FAQ

Relais is built cleanly on open, standard Reticulum protocols so you are never locked into a walled garden. You can message, share telemetry, browse NomadNet sites, and hold encrypted calls with users running compatible Reticulum applications.

---

## 1. Protocol Interoperability Matrix

Relais targets **RNS `1.6.2`**, **LXMF `1.3.2`**, and **LXST `0.6.2`**:

| Peer Client | Text & Attachments | Voice Notes / Media | Location / Telemetry | Voice & Video Calls (`LXST`) | NomadNet Pages |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Relais (Android & Desktop)** | ✅ Full (`0x5201`-`0x5206` extensions) | ✅ Full (Opus voice notes, images, files <= 8 MB) | ✅ Pins + live telemetry + sensors | ✅ Full duplex, Walkie-Talkie & 1:1 Video (`0x5210`-`0x5212`) | ✅ Built-in browser |
| **Sideband** | ✅ Full LXMF delivery + Propagation | ✅ Compatible (`LXMF` audio/image/file fields) | ✅ Full `FIELD_TELEMETRY` & `FIELD_TELEMETRY_STREAM` | ✅ Compatible `lxst.telephony` Opus voice (ignores video) | ✅ Opens NomadNet pages |
| **Columba / MeshChat** | ✅ Standard LXMF delivery | ✅ Standard LXMF attachments | ✅ Standard telemetry / pins | - (depends on peer LXST support) | ✅ Shared Reticulum ecosystem |
| **NomadNet / `lxmd`** | ✅ Standard LXMF + Propagation Nodes | ✅ Standard LXMF fields | ✅ Ignorable optional extensions | - | ✅ Native Micron (`.mu`) hosting |

### Relais Optional LXMF Extension Fields (`0x5201`-`0x5206`) & Video Channel (`0x5210`-`0x5212`)

Relais preserves official LXMF `1.3.2` keys (`FIELD_COMMENT = 0x41`, `FIELD_CONTINUATION = 0x42`) and places Relais-specific enhancements strictly inside `0x5201`-`0x5206` (LXMF fields) and `0x5210`-`0x5212` (in-link Reticulum Channel video signaling), which non-Relais peers safely ignore:

| Field / Channel Key | Feature |
| :--- | :--- |
| `0x5201` | Read receipts |
| `0x5202` | Interactive Contact Cards (including Introduce Contact) |
| `0x5203` | Peer capabilities negotiation |
| `0x5204` | Explicit chat Location Pin (`FIELD_LOCATION_PIN`) |
| `0x5205` | Emoji reaction removal |
| `0x5206` | Typing indicators (auto-suppressed over LoRa/BLE) |
| `0x5210`-`0x5212` | In-link 1-to-1 encrypted video call signaling (negotiation, camera/quality state, keyframe/PLI requests; auto-blocked on LoRa/BLE) |

---

## 2. Frequently Asked Questions

### Do I need an internet connection to use Relais?
**No.** Relais discovers peers directly over local **Wi-Fi / hotspot (AutoInterface)**, **Bluetooth Low Energy (BLE)**, or external **LoRa RNode** hardware. TCP interfaces are completely optional when you also want to bridge over cellular, LAN, VPN, or community Reticulum relays across the internet.

### Why didn't a message arrive immediately when my friend's phone was off?
LXMF direct delivery requires the recipient's node to be reachable. Configure a **Propagation Node** in **Advanced → Propagation Node**: Relais will deposit encrypted messages on the propagation relay automatically, and your friend's device will fetch them as soon as it reconnects and syncs.

### How large can sent files and videos be?
Relais caps outbound LXMF attachments at **8 MB** to protect mesh throughput and propagation compatibility. Photos and videos picked through **Photo / Video** are automatically optimized/compressed so they traverse mesh links reliably.

### Why did Android ask for Battery Exemption ("Background Reliability")?
Because Relais does **not** depend on Google Play Services or Firebase Cloud Messaging (FCM), there is no central push server waking the app up. Granting **Unrestricted Battery Usage** lets `RelaisNodeService` (`FOREGROUND_SERVICE_REMOTE_MESSAGING`) keep your Reticulum interfaces alive reliably in the background.

### What happens if someone I don't know messages or calls me?
By default, **Allow Unknown Callers** is **disabled**, and unknown incoming messages are either blocked or quarantined inside **Message Requests** depending on your [Privacy Settings](Privacy-Requests-and-Security). Strangers cannot ring your phone or trigger inbox notifications unless you accept them.

### Can I transfer everything to a new Android phone or Desktop PC?
Yes. Export a passphrase-protected `.relaisbackup` (`RELBAK1`) from **Settings → Encrypted Backup**, copy it to your new device, and choose **Restore an encrypted backup** during onboarding. Your identity hash, contacts, chats, groups, and vaulted media all transfer intact.

---

**[← Back to Wiki Home](Home)**
