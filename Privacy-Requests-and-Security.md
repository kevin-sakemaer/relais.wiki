# Privacy, Requests & Security

Relais follows a **default-closed privacy model**: strangers cannot drop messages straight into your main inbox or ring your phone uninvited unless you explicitly opt in. Every privacy toggle is controlled locally—never synced to a cloud profile.

---

## 1. Privacy Settings (`Settings → Privacy`)

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/29-privacy-settings.png" alt="Privacy Settings on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/29-privacy-settings.png" alt="Privacy Settings on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Privacy Toggles & What They Control

| Setting | Default | Behavior |
| :--- | :--- | :--- |
| **Send Read Receipts** (`0x5201`) | Enabled | Notifies trusted peers when you open and read their messages. Disabling stops sending read receipts (and hides incoming receipt confirmations depending on symmetry). |
| **Typing Indicators** (`0x5206`) | Enabled | Shows peers when you are actively composing a message. Automatically disabled over LoRa/BLE interfaces to save mesh airtime. |
| **Unknown Senders / Message Requests** | **Disabled (Default-Closed)** or Quarantined | When disabled/restricted, messages from non-contacts are **never** placed in your main Chats inbox or allowed to trigger notifications; instead, you can quarantine them in **Message Requests** or block them silently. |
| **Allow Unknown Callers** | **Disabled (Default-Closed)** | Blocks incoming LXST calls from peers who are not in your trusted contacts list so strangers cannot ring your device. |
| **Discovery / Public Announce Name** | Enabled | Controls whether your display name is included in periodic Reticulum destination announces or kept anonymous. |
| **Blocked Contacts** | Empty | Review previously blocked destinations and unblock any peer if desired. |

---

## 2. Message Requests (Quarantined Unknown Senders)

When incoming messages from unknown destinations are held for review, Relais isolates them in a dedicated **Message Requests** inbox. They stay isolated from your main Chats list, never auto-download attachments onto public storage, and never generate read receipts until accepted.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/30-message-requests.png" alt="Message Requests Quarantine on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/30-message-requests.png" alt="Message Requests Quarantine on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Actions on a Message Request

| Action | Effect |
| :--- | :--- |
| **Preview Safely** | Read the sender's display name, destination hash, and text message without sending a read receipt. Unsolicited media remains safely inside the vault behind an explicit reveal guard. |
| **Accept** | Promotes the sender to a trusted contact, moves the conversation into your main **Chats** list, and enables normal replies and calls. |
| **Decline / Delete** | Removes the request conversation and its data locally without replying. |
| **Block** | Permanently ignores future messages and calls from that Reticulum destination hash. |

---

**Next**: [Settings, Appearance, Backup & Sharing →](Settings-Appearance-Backup-and-Sharing)
