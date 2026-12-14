# Interface & Adaptive Navigation

Relais uses one shared adaptive UI engine across Android Phone, Android Tablet, and Desktop. Depending on available screen width (`widthDp`), the shell automatically switches between a single-pane compact view and a multi-pane desktop-class workspace.

---

## 1. Adaptive Breakpoints

```mermaid
flowchart LR
    W["Window Width (dp)"] --> C["< 840 dp: COMPACT (Phone)"]
    W --> M["840 – 1099 dp: MEDIUM_SPLIT (Small Tablet)"]
    W --> E[">= 1100 dp: EXPANDED_SPLIT (Tablet Landscape / Desktop)"]

    C --> C1["Top App Bar + Bottom Nav Bar (Messages / Calls) + FAB"]
    M --> M1["Left Nav Rail (80dp) + Master List (320dp) + Detail Pane"]
    E --> E1["Left Nav Rail (80dp) + Master List (360dp) + Detail Pane + Side Inspector (360dp)"]
```

- **`COMPACT` (`< 840dp`)**: Displays one screen at a time. Top bar carries actions; a bottom navigation bar switches between **Messages** and **Calls**.
- **`MEDIUM_SPLIT` (`840–1099dp`)**: Switches bottom navigation to a left **Navigation Rail** (`80dp`) and keeps the master list (`320dp`) visible beside the active conversation or call pane. Opening a contact profile or shared media inspector replaces the detail pane.
- **`EXPANDED_SPLIT` (`>= 1100dp`)**: Widen master list to `360dp` and opens a **4th Side Inspector Pane (`360dp`)** on the right whenever you inspect a contact profile, group info, or shared media, letting you read messages and inspect contact fingerprints simultaneously.
- Full-workspace views (**Settings**, **Advanced**, **QR Code**) automatically expand into the main workspace area and hide the master list to maximize room.

---

## 2. Main Chats Screen & Shell Elements

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/04-chats-list.png" alt="Relais Chats List on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/04-chats-list.png" alt="Relais 3-Pane Split Chats List on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Top Header, Rail & Bottom Bar Elements

| UI Element | Location (Phone / Tablet) | Function & Behavior |
| :--- | :--- | :--- |
| **Animated Relais Logo** | Top-left of Top Bar / Top of Navigation Rail | Pulses subtly during active LXMF message syncs or network discovery. |
| **Title (`Relais`)** | Top Bar (Phone) / Master List Header (Tablet) | App title in the main Messages tab; changes to **Calls** on the Calls tab. |
| **Connectivity Status Pill** | Right of title (`SharedConnectivityStatusPill`) | Shows real-time Reticulum node reachability with color-coded status dot (see table below). Tapping it opens [Network & Advanced Tools](Network-and-Advanced). |
| **Search Icon (`🔍`)** | Top-right of Chats header | Toggles inline real-time search across conversations and contacts. |
| **QR Code Icon** | Top Bar (Phone) / Navigation Rail (Tablet) | Opens the dual-tab **My QR Code / Scan QR** sheet for instant peer exchange. |
| **Overflow Menu (`⋮`)** / **Rail Icons** | Top-right `⋮` (Phone) / Lower Navigation Rail (Tablet) | Quick access to **New group**, **Archived** (when archived chats exist), **Settings**, and **Advanced**. On Tablet & Desktop, **Settings** and **Advanced** live directly in the Navigation Rail footer. |
| **Messages / Calls Switcher** | Bottom Navigation Bar (Phone) / Top of Navigation Rail (Tablet) | Switches between **Messages** and **Calls**. Unread chat count and missed call badges render directly on the tabs. |
| **Compose FAB (`New Chat`)** | Bottom-right of Chats list | Opens the [Contacts Picker](Contacts-and-QR-Codes) to start a 1:1 chat, message an existing contact, or create a group. |
| **Welcome Empty Detail State** | Right pane on Tablet/Desktop before selecting a chat | Shows the branded logo card, local node status, and quick-launch action buttons (**New chat**, **My QR code**, **Scan QR**). |

### Connectivity Status Pill States

| State | Color Dot | Meaning |
| :--- | :--- | :--- |
| **Connected** | Green (`#22A06B`) | At least one Reticulum interface is connected (such as an active TCP relay, RNode, or discovered peer transport). |
| **Local network** | Blue (`#0B66E4`) | Local peer-to-peer links (Wi-Fi AutoInterface or BLE) are running with local reachability, without an internet TCP relay. |
| **Connecting…** | Amber (`#CF9F02`) | Relais service is starting interfaces, binding sockets, or negotiating initial link state. |
| **Offline** | Red (`#E34935`) | No Reticulum interfaces are currently enabled or reachable. On Android, an offline banner can prompt you to enable Bluetooth/interfaces. |

### Conversation Row Anatomy

Each row in the Chats list packs several high-signal visual indicators:

1. **Avatar + Online/Pin Badges**:
   - Displays a peer initial badge (color-coded deterministically from their destination hash), a group icon for groups, or a shield icon for **Note to Self**.
   - **Verified Peer Badge**: Small shield/checkmark indicator when you have explicitly verified the peer's fingerprint via QR scan or profile verification.
2. **Row Title & Tag**: Contact nickname, truncated destination hash fallback if unnamed, or group name.
3. **Top-Right Metadata**:
   - **Timestamp**: Relative time (`Just now`, `14:32`, `Yesterday`, or short date).
   - **Pin Icon (`📌`)**: Shown when the conversation is pinned to the top.
   - **Mute Icon (`🔇`)**: Shown when notifications are muted for this chat.
4. **Message Preview Line**:
   - Shows the last message snippet, or friendly attachment labels (`📷 Photo`, `🎤 Voice message`, `📍 Location`, `📎 File`, `👤 Contact`).
   - Outgoing messages show inline status indicators (pending clock, sent, delivered checkmark, or read receipt).
   - While a peer is actively typing (`0x5206`), the preview switches to an animated typing indicator.
5. **Unread Badge Pill**: Circular primary-colored count badge on the right when unread messages are waiting.
6. **Top Shortcut Banners (Conditional)**:
   - **Offline Mesh Banner**: Appears when all interfaces are offline, offering a one-tap link to enable Bluetooth or inspect interfaces.
   - **Message Requests Banner**: Appears at the top of the Chats list whenever unknown senders have pending messages waiting for approval (see [Privacy, Requests & Security](Privacy-Requests-and-Security)).
   - **Archived Chats Row**: Appears at the top or via menu when one or more conversations are archived.

---

## 3. Search & Quick Filtering

Tapping the **Search (`🔍`)** icon opens an inline search bar in the Chats header.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/05-chats-search.png" alt="Searching Conversations on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/05-chats-search.png" alt="Searching Conversations on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Search UI Elements

| Element | Behavior |
| :--- | :--- |
| **Search Input Field** | Filters conversations live as you type, matching both contact/group display names, destination hash prefixes, and recent message text previews. |
| **Clear Search (`✕`)** | Clears the current query text with one tap without closing search mode; tapping back or closing collapses the search bar. |
| **Archived Indicator in Search** | Archived conversations still surface when searched by name, or can be browsed directly via [Archived Chats](Groups-and-Organization). |

---

**Next**: [Contacts & QR Codes →](Contacts-and-QR-Codes)
