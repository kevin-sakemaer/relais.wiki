# Network & Advanced Tools

The **Advanced** workspace exposes full Reticulum control—radio/TCP interfaces, store-and-forward Propagation Nodes, live Network Announces, LXST audio codec testing, the built-in NomadNet browser, and raw cryptographic identifiers.

---

## 1. Advanced Hub

Access **Advanced** from the Navigation Rail (Tablet/Desktop), **Overflow Menu (`⋮`) → Advanced** (Phone), **Settings → Network & Advanced**, or by tapping the **Connectivity Status Pill**.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/36-advanced-hub.png" alt="Advanced Hub on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/36-advanced-hub.png" alt="Advanced Hub on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Sections Inside the Hub

| Section | Purpose |
| :--- | :--- |
| **Network Interfaces** | Manage Wi-Fi AutoInterface, Bluetooth Low Energy mesh, LoRa RNode hardware, and TCP Client/Server relays. |
| **Propagation Node** | Choose or inspect store-and-forward LXMF propagation relays and sync queued offline messages. |
| **Network Announces** | Live feed of discovered peers, propagation nodes, NomadNet pages, and LXST endpoints. |
| **Call Audio & Diagnostics** | Configure default Opus bitrate/latency profile and run local audio loopback tests. |
| **NomadNet Pages** | Open the decentralized Micron markup browser (`nomadnetwork.node`) to read mesh bulletin boards. |
| **Technical Identity** | Inspect your full public keys, LXMF / LXST destination hashes, and node announce controls. |

---

## 2. Network Interfaces

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/37-advanced-interfaces.png" alt="Network Interfaces on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/37-advanced-interfaces.png" alt="Network Interfaces on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Supported Interface Types

| Interface | How It Works |
| :--- | :--- |
| **AutoInterface (LAN / Wi-Fi Direct / Hotspot)** | Zero-config IPv6 multicast peer discovery on the same local Wi-Fi network or mobile hotspot. Great for offline group gatherings. |
| **Bluetooth Low Energy (`BLE`)** | Short-range off-grid peer discovery and direct multi-hop mesh between Android/Desktop devices with zero Wi-Fi or cellular coverage. |
| **LoRa RNode (USB Serial / Bluetooth SPP)** | Connects external **RNode** LoRa transceivers (e.g., Heltec, T-Beam, RAK) with configurable frequency, bandwidth, spreading factor, coding rate, and TX power. |
| **TCP Client Interfaces** | Connects over the internet, VPN, Tor, or private LAN to community Reticulum transport hubs or your own VPS relay (`host:port`). Includes curated presets (such as **Sideband Hub**, **noDNS1**, **Dublin Hub**, etc.) plus custom host/port addition, enable/disable toggles, and real-time RX/TX status badges. |

---

## 3. Propagation Node (Store-and-Forward)

When a friend's phone is powered off or out of range, direct LXMF delivery cannot complete immediately. Configuring a **Propagation Node** (`lxmf.propagation`) lets Relais deposit encrypted messages on a relay node until the recipient comes back online and syncs.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/38-advanced-propagation.png" alt="Propagation Node Configuration on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/38-advanced-propagation.png" alt="Propagation Node Configuration on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Key Controls

- **Active Propagation Node**: Paste a 32-hex propagation hash or select one discovered in **Network Announces**.
- **Sync Now**: Manually triggers a propagation fetch to pull any waiting messages deposited for your identity while you were offline.
- **Auto-Select Discovered Nodes**: Pick quickly from nearby/announced `lxmf.propagation` relays with hop count and last-seen metadata.

---

## 4. Network Announces

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/39-advanced-announces.png" alt="Network Announces Feed on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/39-advanced-announces.png" alt="Network Announces Feed on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Announce Aspects & Quick Actions

Each heard Reticulum announce displays its announced name, aspect badge, hop distance, receiving interface, and relative timestamp:
- **Filter Chips**: Filter rapidly by **All**, **Peers** (`lxmf.delivery`), **Propagation** (`lxmf.propagation`), **NomadNet** (`nomadnetwork.node`), or **Calls** (`lxst.telephony`).
- **Send Announce Now**: Broadcasts your own presence across active interfaces so nearby or newly connected peers resolve your path immediately.
- **Tap an Entry**: Start a chat with a peer, set a node as your Propagation Node, open a NomadNet page in the browser, or inspect its destination hash.

---

## 5. Call Audio & Diagnostics

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/40-advanced-call-audio.png" alt="Call Audio Diagnostics on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/40-advanced-call-audio.png" alt="Call Audio Diagnostics on Android Tablet" width="540">
    </td>
  </tr>
</table>

- **Default Opus Profile**: Pick the default codec profile for new calls (`MQ` 8 kbps, `HQ` 16 kbps, `SHQ` 32 kbps stereo, or `LL` 12 kbps 20ms low latency).
- **Audio Hardware / Echo Cancellation Controls**: Tune capture/playback behavior and run an offline microphone → Opus encode → Opus decode → speaker **Audio Self-Test** before placing field calls.

---

## 6. NomadNet Pages Browser (`nomadnetwork.node`)

Relais includes a native **NomadNet Micron Markup (`mu`)** browser—allowing you to browse decentralized mesh websites, community directories, weather/alert bulletins, and status boards over Reticulum without HTTP or DNS.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/41-advanced-nomadnet.png" alt="NomadNet Pages Browser on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/41-advanced-nomadnet.png" alt="NomadNet Pages Browser on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Browser Features

- **Node & Page Address Bar**: Enter `<node_hash>:/page/index.mu` or tap any NomadNet node discovered in **Network Announces**.
- **Rich Micron Rendering (`MicronParser`)**: Supports headings (`>`, `>>`, `>>>`), bold/italic/underline/colors, horizontal dividers, alignment blocks, interactive clickable links (`[Label\`:/page/subpage.mu]`), and subpage navigation history (**Back** / **Refresh**).
- **Zero WebView Tracking**: Pages are fetched purely over Reticulum Links/Resource requests (`RNS`) and rendered natively in Compose—no external browser, no cookies, no IP leaks.

---

## 7. Technical Identity

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/42-advanced-technical-id.png" alt="Technical Identity Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/42-advanced-technical-id.png" alt="Technical Identity Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Identifiers Displayed

| Field | Use Case |
| :--- | :--- |
| **LXMF Delivery Destination Hash** | Your primary messaging address (`lxmf.delivery`) shared with peers and Sideband/Columba/MeshChat users. |
| **LXST Telephony Destination Hash** | Your voice calling endpoint (`lxst.telephony`). |
| **Identity Hash & Public Key Fingerprint** | Underlying Reticulum Identity hash and SHA fingerprint for cryptographic verification or manual peering on CLI tools like `rnstatus` / `lxmd`. |
| **One-Tap Copy Actions** | Copies each hex hash cleanly for config files, testing scripts, or sharing. |

---

**Next**: [Desktop Client Guide →](Desktop-Client-Guide)
