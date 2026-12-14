# Location, Maps & Telemetry

Relais separates **explicit chat location pins** from **continuous silent telemetry**—giving you crisp trail/position tracking on **MapLibre** without flooding conversation threads with repetitive location cards.

---

## 1. Location Picker (`+ → Location`)

Open the composer attachment sheet and tap **Location** to share either a **one-time pin** or start **timed live location sharing**.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/24-location-picker.png" alt="Location Picker on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/24-location-picker.png" alt="Location Picker on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Control | Purpose & Behavior |
| :--- | :--- |
| **Interactive MapLibre / OSM Preview** | Shows your current GPS fix with center crosshair and accuracy halo. Pan or tap to adjust a manual pin if desired, or snap back with the recenter button. |
| **Send Current Location (One-Time Pin)** | Attaches `FIELD_LOCATION_PIN (0x5204)` to an LXMF message so a crisp static location card appears in the conversation thread. |
| **Share Live Location (Duration Chips)** | Choose **`15 min`**, **`1 hour`**, **`8 hours`**, or **`Unlimited`** to broadcast periodic encrypted Sideband-compatible `FIELD_TELEMETRY` / `FIELD_TELEMETRY_STREAM` samples while sharing is active. |
| **Stop Live Sharing** | Available both in the conversation banner and inside the picker to halt live GPS streaming immediately. |

> [!NOTE]
> **Telemetry vs. Chat Pins**: Silent live telemetry and Sideband piggybacked telemetry feed your contact's `contact_telemetry_samples` history directly **without** creating spurious chat bubbles. Only explicit pins (`0x5204`) create location message cards in chat.

---

## 2. Interactive Telemetry Map & Track Replay

Tap a location card inside a conversation, the **📍** pin icon in a contact's header, or **View Location** in [Contact Profile](Contacts-and-QR-Codes) to open the **Telemetry Map**.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" valign="top" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/25-telemetry-map.png" alt="Interactive Telemetry Map with 24h Track on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/25-telemetry-map.png" alt="Interactive Telemetry Map with 24h Track on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Map Controls & Telemetry Cards

| Element | Purpose & Behavior |
| :--- | :--- |
| **MapLibre Vector/Raster Canvas** | Renders the peer's latest marker, polyline track history across sampled points, directional heading, and accuracy circle. |
| **Summary Banner Card** | Shows peer name, latest coordinates (`lat, lon`), relative last-update timestamp, altitude, speed, and peer battery indicator (e.g., `84%`) when reported by LXMF telemetry. |
| **Time Window Filter / Scrubbing** | Switch between latest fix and recent track history (e.g., 24h path) to inspect movement over time. |
| **Copy Coordinates / Open in Maps** | Copies decimal coordinates or launches an external navigation app if you need turn-by-turn directions. |
| **Sensors Toggle** | Switches to or expands the **Telemetry Sensors** breakdown card when additional environmental/device sensors are present. |

---

## 3. Telemetry Sensors Sheet

When a peer or Sideband/Reticulum telemetry node reports rich `LXMF` sensor payloads (battery voltage/percentage, temperature, barometric pressure, humidity, altitude, speed, satellites, custom physical sensors), Relais parses and visualizes them in the **Telemetry Sensors** view.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/26-telemetry-sensors.png" alt="Telemetry Sensors Sheet on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/26-telemetry-sensors.png" alt="Telemetry Sensors Sheet on Android Tablet" width="540">
    </td>
  </tr>
</table>

- Displays structured sensor tiles (for example **Battery**, **Position / Altitude / Speed**, **Temperature**, **Humidity**, **Pressure**, **Light**, etc.) with exact values, units, and timestamp of the newest telemetry packet.
- Fully interoperable with **Sideband** telemetry streams using standard Reticulum MsgPack sensor IDs.

---

**Next**: [Privacy, Requests & Security →](Privacy-Requests-and-Security)
