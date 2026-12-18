# Voice, Video Calls & Walkie-Talkie

Relais implements encrypted real-time voice calling over **LXST `0.6.2`** (`lxst.telephony`) using **RFC 6716 Opus** audio framing, plus optional **1-to-1 encrypted video calling** over the same Reticulum Link (`0x5210`-`0x5212` channel messages) and a dedicated **Walkie-Talkie (Push-to-Talk)** mode.

---

## 1. Calls History Tab

Switch to the **Calls** tab from the Bottom Navigation Bar (Phone) or Left Navigation Rail (Tablet / Desktop).

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/21-calls-list.png" alt="Calls History Tab on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/21-calls-list.png" alt="Calls History Tab on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Element | Purpose & Behavior |
| :--- | :--- |
| **Call History Rows** | Shows peer avatar, display name, direction icon (**Outgoing** `↗`, **Incoming** `↙`, or **Missed** in red), timestamp, and call duration. |
| **Quick Callback Icon (`📞`)** | Tapping the phone icon on any row immediately initiates an LXST voice call to that peer. |
| **New Call FAB** | Bottom-right action button to pick any trusted contact and place a new call. |
| **Unknown Callers Privacy** | By default, calls from unknown peers are silently blocked (see [Privacy, Requests & Security](Privacy-Requests-and-Security)). |

---

## 2. Outgoing & Incoming Call States

Relais adapts incoming/outgoing call screens smoothly to Phone (full-screen Activity, including over lock screens when Full-Screen Incoming Calls permission is granted) and Tablet/Desktop (embedded pane + system notification).

<table>
  <tr>
    <th align="center" width="38%">Android Phone — Outgoing Ringing (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet — Incoming Call (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/22b-call-outgoing.png" alt="Outgoing Ringing Call on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/22b-call-incoming.png" alt="Incoming Call Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

- **Outgoing Call**: Resolves the Reticulum path to the peer's `lxst.telephony` destination, negotiates codec profile, plays a subtle ringback status (*"Calling…"* / *"Ringing…"*), and lets you toggle **Mute**, **Speaker**, or **Bluetooth** before the peer answers.
- **Incoming Call**: Shows caller avatar, name, verified status, and two clear actions: **Accept** (green) and **Decline** (red).

---

## 3. Active Full-Duplex Call & Controls

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet Embedded Call Pane (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/22-call-active.png" alt="Active Encrypted Call on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/22-call-active.png" alt="Active Embedded Call on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Call Controls Explained

| Control | Function & Behavior |
| :--- | :--- |
| **Live Call Timer & Status** | Shows connected elapsed time (`MM:SS`) and current audio codec / link state badge (e.g., `Opus HQ`). |
| **Audio Quality Menu (`⋮` Top-Right)** | Lets you switch Opus audio profile mid-call or before calling (see table below). |
| **Mute** | Cuts microphone capture locally while keeping incoming audio audible. |
| **Speaker** | Toggles between earpiece and loudspeaker on mobile devices. |
| **Bluetooth** | Routes call audio to connected Bluetooth headsets/car kits when available. |
| **Walkie-talkie** | Switches the call to Half-Duplex Push-to-Talk mode and signals `PREFERRED_MODE` over the LXST link so both ends stay in sync. |
| **End Call (Red Button)** | Tears down the LXST link cleanly and logs duration to Call History. |

### Opus Audio Profiles (`LXST`)

| Profile | Bitrate | Frame Size | Channels | Best Used For |
| :--- | :--- | :--- | :--- | :--- |
| **`MQ` (Medium Quality)** | `8 kbps` | `60 ms` | Mono | Very weak links, cellular edge, long-range relays |
| **`HQ` (High Quality)** | `16 kbps` | `60 ms` | Mono | **Default** balanced clarity and bandwidth |
| **`SHQ` (Super High Quality)** | `32 kbps` | `60 ms` | Stereo (`2ch`) | LAN / Wi-Fi / fast TCP links when fidelity matters |
| **`LL` (Low Latency)** | `12 kbps` | `20 ms` | Mono | Fast interactive back-and-forth with minimal buffering |

---

## 4. Walkie-Talkie (Push-to-Talk) Mode

Tapping **Walkie-talkie** swaps the center view for a tactile **Hold to talk** button ideal for noisy environments, field teams, or low-duty-cycle links.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/23-call-walkie-talkie.png" alt="Walkie-Talkie Hold-to-Talk on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/23-call-walkie-talkie.png" alt="Walkie-Talkie Hold-to-Talk on Android Tablet" width="540">
    </td>
  </tr>
</table>

- **Press & Hold (`Hold to talk`)**: Unmutes your mic and transmits Opus audio packets only while your finger (or mouse button) is held down.
- **Release**: Immediately stops transmit and listens cleanly for the peer's turn.
- **Tap `Walkie-talkie` again** to return seamlessly to Full Duplex mode.

---

## 5. 1-to-1 Encrypted Video Calls

Start a video call using the **Video Call icon** in the conversation header (or turn your camera on during an existing voice call). Video and audio buttons are automatically disabled whenever another call is already active.

<table>
  <tr>
    <th align="center" width="38%">Android Phone - Active Video Call (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet - Active Video Call (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/22c-call-video.png" alt="Active Encrypted Video Call on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/22c-call-video.png" alt="Active Encrypted Video Call on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Key Capabilities & Technical Design

| Aspect | Behavior |
| :--- | :--- |
| **End-to-End Encryption** | Video frames travel strictly over the active ephemeral **Reticulum Link** established for the LXST call (X25519 + Ed25519 session keys), never through an external media server or WebRTC relay. |
| **Codecs & Capture** | **Android**: hardware-accelerated **H.264** (`MediaCodec` + Camera2) with portrait-locked orientation handling. **Desktop**: **VP8** (`libvpx`) with webcam capture via `openpnp-capture`. Both peers negotiate codec support cleanly over the link. |
| **Signaling** | Uses optional in-link Reticulum Channel messages **`0x5210`-`0x5212`** (offer/answer, camera state, keyframes/PLI, and quality control) so non-video Reticulum peers (such as Sideband) safely ignore video messages while voice stays compatible. |
| **Adaptive Quality (up to 720p)** | Dynamically adjusts resolution, framerate, and bitrate based on real link RTT and loss, scaling smoothly up to **720p** on fast Wi-Fi/LAN or broadband TCP links. |
| **Strict Audio Priority** | A priority transmit scheduler always drains **Opus audio** packets before video frames, keeping voice clear even during momentary congestion. |
| **Automatic LoRa / BLE Guard** | Video calling is automatically blocked and disabled over constrained **LoRa RNode** and **BLE** links so airtime is never saturated. |
| **Self-Healing Recovery** | Built-in watchdogs automatically handle asymmetric starts (e.g., caller starts video while callee answers audio-only), recover out of temporary audio fallback, trigger hardware-to-software decoder fallback on Android, retry initial keyframes/PLI, and restart stalled capture sessions without hanging up the call. |
| **In-Call Controls** | Uniformly spaced buttons for **Mute**, **Camera On/Off** (and Front/Rear switch on Android), **Speaker / Bluetooth**, **Walkie-talkie** (audio mode), and **End Call**. |

---

## 6. Persistent Notification & Return-to-Call Banner

- **Android persistent call notification**: During any active call, Android displays an ongoing notification with elapsed time and quick return/hangup actions so you can always jump straight back into the call screen. It clears automatically when the call ends.
- **In-conversation active-call banner**: Opening the conversation of the peer you are currently calling shows a persistent banner at the top to return immediately to the call view.
- **Tablet & Desktop Return-to-Call banner**: An active call runs inside an **Embedded Call Pane**, so you can browse other conversations, look at maps, or check settings without hanging up. Whenever you navigate away from the call pane, a persistent green **Return-to-Call Banner** anchors across the top of the workspace:

<table>
  <tr>
    <th align="center" width="100%">Android Tablet — Persistent Active Call Banner</th>
  </tr>
  <tr>
    <td align="center">
      <img src="images/tablet/23b-return-to-call-banner.png" alt="Return to Active Call Banner on Android Tablet" width="600"><br>
      <sub>Displays <code>Call in progress · Peer Name · MM:SS</code> with instant <strong>Return</strong> and <strong>Hangup</strong> buttons</sub>
    </td>
  </tr>
</table>

---

**Next**: [Location, Maps & Telemetry →](Location-Maps-and-Telemetry)
