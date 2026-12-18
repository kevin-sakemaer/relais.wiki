# Messaging & Conversations

Every message in Relais is packaged as an **LXMF `1.3.2` message**, encrypted end-to-end with the recipient's Reticulum keypair, and routed automatically across whichever interface can reach them — direct LAN/Wi-Fi, Bluetooth Low Energy, LoRa RNode, TCP relay, or asynchronous store-and-forward Propagation Node delivery.

---

## 1. Conversation Thread Anatomy

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/11-conversation-thread.png" alt="Conversation Thread on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/11-conversation-thread.png" alt="Conversation Thread on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Top Header Bar

| Element | Purpose & Behavior |
| :--- | :--- |
| **Back Arrow** (Phone / Medium Split) | Returns to the Chats list. |
| **Peer Avatar + Name + Subtitle** | Tapping anywhere on the title/avatar opens the [Contact Profile](Contacts-and-QR-Codes#3-contact-profile--verification-inspector) (or [Group Info](Groups-and-Organization) for groups). The subtitle shows reachability status, typing indicator (*"typing…"* via field `0x5206`), or live location indicator. |
| **Voice Call Icon (`📞`)** | Starts an encrypted LXST voice call directly with this peer. Disabled when another call is already active; hidden for Note to Self and un-callable entries. |
| **Video Call Icon (`📹`)** | Starts an encrypted 1-to-1 video call with this peer over the Reticulum Link (automatically blocked on LoRa/BLE links and disabled when another call is active). |
| **Location / Telemetry Pin Icon (`📍`)** | Appears when the contact has shared telemetry or live location; opens the [Telemetry Map](Location-Maps-and-Telemetry). |
| **Search Icon (`🔍`)** | Opens inline in-conversation search (replaces the former redundant Info button — tap the avatar/name to open Contact Profile, Group Info, or Note to Self Shared Media). Empty query lists all messages excluding call/video events (no swipe-to-reply or long-press menus); typing filters live (case- and accent-insensitive, multi-word) and tapping any result jumps straight to that message in the full thread. |

### Message Bubbles, Timeline & Delivery Indicators

- **Day Dividers & Sticky Date Pill**: Messages are separated cleanly by day headers (*Today*, *Yesterday*, weekday names for the last 7 days, and full dates for older messages). While scrolling through history, a compact **sticky date pill** appears at the top (hidden for *Today*) and fades out automatically when scrolling stops.
- **Inline Call History Entries**: Voice and video calls with this peer appear inline in the conversation timeline between messages, displaying call type, timestamp, and duration.
- **Active-Call Banner**: When a call is active with this contact, a banner anchors at the top of the conversation so you can return directly to the call screen.
- **Grouped Bubbles**: Consecutive messages from the same sender within a short time window automatically cluster with refined corner radii and timestamps.
- **Reply Quote Strip**: Swiping right on any bubble (or picking **Reply** in Message Actions) attaches a quote preview above the composer. Tapping a quote inside a bubble scrolls directly to the quoted message and briefly highlights it.
- **Delivery Status Icons** (outgoing messages):
  - **Clock / Pending**: Queued locally in the outbound dispatcher (`RelaisOutboundDispatcher`), awaiting path resolution or propagation upload.
  - **Single Check**: Handed off to direct transport or propagation relay.
  - **Double Check**: Confirmed delivered to the recipient's LXMF destination.
  - **Highlighted / Colored Double Check**: Read receipt received (`0x5201`, when enabled on both sides).
  - **Retry Banner / Failed Badge**: Appears if delivery exhausted retries; lets you retry immediately or forward via Propagation Node.
- **Emoji Reaction Chips**: Reactions attach cleanly underneath the message bubble with counts. Tapping an existing chip toggles your own reaction (removing it sends `0x5205`).
- **Inline Rich Bubbles**: Images (with blur/download state if large), playable voice notes with waveform/duration + playback speed, file cards with extension/size, interactive location pin cards (`0x5204`), and one-tap Contact Cards (`0x5202`).
- **Scroll-to-Bottom Pill**: Appears when scrolled up through history, showing unread message count if new messages arrive while reading older messages.

---

## 2. Composer Bar & Attachments Picker (`+`)

The bottom **Composer Bar** adapts dynamically between text drafting, quoted replies, attachment picking, and hands-free voice note recording.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/12-attachment-picker.png" alt="Attachment Picker Sheet on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/12-attachment-picker.png" alt="Attachment Picker Sheet on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Composer & Picker Controls

| Control | Behavior |
| :--- | :--- |
| **`+` Attachment Button** | Opens the 5-tile **Attachment Picker** sheet (also displays a subtle caption field or direct picker actions). |
| **Photo / Video** | Picks media from your gallery. Images are optimized; videos are automatically compressed to stay mesh-friendly. |
| **Camera** | Captures a new photo directly inside Relais without saving unencrypted copies to third-party cloud galleries. |
| **File** | Attaches any document/archive up to the **8 MB LXMF attachment cap**, stored locally encrypted inside `RELVAULT1`. |
| **Location** | Opens the [Location Picker](Location-Maps-and-Telemetry) to send a one-time pin or start timed live location sharing. |
| **Contact** | Opens your contact list to send a `0x5202` interactive Contact Card inside the chat. |
| **Voice Note Hold (`🎤`)** | When the text box is empty, **press and hold** the microphone button to record an Opus-encoded voice note. **Slide left** while holding to cancel cleanly before releasing; release normally to send immediately. |
| **Send Button (`➤`)** | Replaces the microphone icon as soon as text or a reply/attachment is queued. |

> [!TIP]
> On bandwidth-constrained **LoRa / BLE** links, typing indicators (`0x5206`) are automatically suppressed to avoid wasting airtime.

---

## 3. Message Actions & Reactions

Long-press any message bubble (or **right-click** on Desktop / Tablet with a mouse) to open the **Message Actions** sheet.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/13-message-actions.png" alt="Message Actions and Reactions on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/13-message-actions.png" alt="Message Actions and Reactions on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Available Actions

| Action | Description |
| :--- | :--- |
| **Quick Emoji Reaction Bar** | Top strip of quick reactions (`👍`, `❤️`, `😂`, `😮`, `😢`, `🙏`, plus full emoji picker) to react without typing a reply. |
| **Reply** | Quotes the selected message above the composer. |
| **Copy** | Copies message text to clipboard (for text messages). |
| **Forward** | Forwards the message or attachment to another contact or group. |
| **Save / Export Attachment** | For media/file messages, exports a decrypted copy out of the vault to device Downloads/Gallery. |
| **Info** | Opens the detailed **Message Info** delivery inspector (see Section 4). |
| **Retry Send** | Shown on failed outbound messages to re-queue delivery immediately. |
| **Delete** | Deletes the message locally from your encrypted database (and clears any orphaned attachment blob). |

---

## 4. Message Info (Delivery & Cryptographic Metadata)

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/14-message-info.png" alt="Message Info Delivery Inspector on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/14-message-info.png" alt="Message Info Delivery Inspector on Android Tablet" width="540">
    </td>
  </tr>
</table>

The **Message Info** dialog is especially useful on mesh networks where messages travel opportunistically:
- **Timestamps**: Exact creation time, transmission time, delivery confirmation time, and read receipt time (if sent).
- **Transport Path / Method**: Whether the LXMF message went **Direct** (end-to-end link) or **Propagated** (via a store-and-forward Propagation Node).
- **LXMF Message Hash / ID**: Short/full LXMF message identifier for technical debugging.
- **Per-Member Group Breakdown**: For group messages, shows individual delivery/read state per group member.

---

## 5. Note to Self

Relais includes a built-in **Note to Self** conversation encrypted under your own vault key. It never transmits data over the network unless you explicitly export a backup, making it ideal for private drafts, coordinates, voice memos, or mesh test payloads.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/15-note-to-self.png" alt="Encrypted Note to Self on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/15-note-to-self.png" alt="Encrypted Note to Self on Android Tablet" width="540">
    </td>
  </tr>
</table>

---

**Next**: [Groups & Organization →](Groups-and-Organization)
