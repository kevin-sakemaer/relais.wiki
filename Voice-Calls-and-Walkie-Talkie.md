# Voice Calls & Walkie-Talkie

Relais implements encrypted real-time voice calling over **LXST `0.6.2`** (`lxst.telephony`) using **RFC 6716 Opus** audio framing—providing low-bandwidth, peer-to-peer encrypted calls over Wi-Fi, TCP relays, or local mesh links, including a dedicated **Walkie-Talkie (Push-to-Talk)** mode.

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

## 5. Return-to-Call Banner (Multitasking on Tablet & Split View)

On Tablet and Desktop, an active call runs inside an **Embedded Call Pane**, so you can browse other conversations, look at maps, or check settings without hanging up. Whenever you navigate away from the call pane, a persistent green **Return-to-Call Banner** anchors across the top of the workspace:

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
