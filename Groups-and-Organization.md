# Groups & Organization

Relais supports decentralized multi-peer groups (no group server required) as well as quick conversation housekeeping actions like pinning, muting, marking unread, archiving, and deleting.

---

## 1. Creating a Group

You can create a group from the **Overflow Menu (`⋮`) → New group** on Phone or directly from the **Contacts Picker** header.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/18-create-group.png" alt="Create Group Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/18-create-group.png" alt="Create Group Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

### UI Elements Explained

| Element | Purpose & Behavior |
| :--- | :--- |
| **Group Name Field** | Name shown to all invited members and in your Chats list. |
| **Search Contacts Filter** | Quickly narrow down long contact lists while assembling group participants. |
| **Selected Members Chips** | Horizontal bar showing chosen contacts; tap `✕` on any chip to remove before creating. |
| **Multi-Select Contact Rows** | Checkboxes to add or remove trusted contacts. |
| **Create Group Button** | Creates the group conversation and sends group membership metadata to every invited member over LXMF. |

---

## 2. Group Conversations & Member Badges

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/19-group-conversation.png" alt="Group Conversation Thread on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/19-group-conversation.png" alt="Group Conversation Thread on Android Tablet" width="540">
    </td>
  </tr>
</table>

### How Groups Differ from 1:1 Chats

- **Color-Coded Sender Labels**: Incoming messages show the sender's display name in a deterministic color directly above the message text so threads remain scannable.
- **Aggregate Delivery Status**: Each outgoing message is fanned out individually to each peer's LXMF destination (ensuring end-to-end encryption per peer and propagation compatibility). Open **Message Info** to check per-recipient delivery progress.
- **Header Subtitle**: Displays total member count (e.g., `3 members`). Tapping the group header opens **Group Info**.

---

## 3. Group Info & Member Management

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet 4-Pane Inspector (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/20-group-info.png" alt="Group Info Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/20-group-info.png" alt="Group Info 4-Pane Inspector on Android Tablet" width="540">
    </td>
  </tr>
</table>

### Controls in Group Info

| Element | Behavior |
| :--- | :--- |
| **Group Avatar & Editable Name** | Tap to rename the group locally or share updated group metadata. |
| **Quick Actions Row** | **Mute notifications** for noisy channels and jump to **Shared Media**. |
| **Add Members (`+`)** | Pick additional contacts to add and notify with the current member roster. |
| **Member Roster List** | Shows every participant (`You` + peers), their verification status, and destination hash. Tapping a peer lets you jump to their 1:1 profile or remove them (where permitted). |
| **Leave Group** | Marks the group left locally and removes you from active participation. |

---

## 4. Conversation Actions (Pin, Mute, Mark Unread, Archive, Delete)

Long-press any row in the **Chats List** (or right-click on Desktop) to open the **Conversation Actions** sheet.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/06-conversation-actions.png" alt="Conversation Actions Sheet on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/06-conversation-actions.png" alt="Conversation Actions Sheet on Android Tablet" width="540">
    </td>
  </tr>
</table>

| Action | Behavior |
| :--- | :--- |
| **Pin / Unpin** | Keeps important threads locked at the top of the Chats list above unpinned conversations. |
| **Mute / Unmute Notifications** | Silences sound/alerts for that thread while still receiving messages normally; shows a `🔇` icon on the row. |
| **Mark as Read / Unread** | Marks an active thread unread to remind yourself to reply later, or clears an unread badge. |
| **Archive / Unarchive** | Moves the conversation out of the main inbox into **Archived Chats**. |
| **Delete Conversation** | Permanently wipes the conversation history and associated vaulted media after confirmation. |

---

## 5. Archived Chats

Archived conversations stay encrypted and quiet until you unarchive them (or receive a new reply, depending on your preference). Access them from the **Archived** row or **Overflow Menu (`⋮`) → Archived**.

<table>
  <tr>
    <th align="center" width="38%">Android Phone (Dark Theme)</th>
    <th align="center" width="62%">Android Tablet (Light Theme)</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="images/phone/07-archived-chats.png" alt="Archived Chats Screen on Android Phone" width="260">
    </td>
    <td align="center" valign="top">
      <img src="images/tablet/07-archived-chats.png" alt="Archived Chats Screen on Android Tablet" width="540">
    </td>
  </tr>
</table>

---

**Next**: [Voice Calls & Walkie-Talkie →](Voice-Calls-and-Walkie-Talkie)
