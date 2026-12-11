# Inventory

This page covers segments and devices: how to add, find, describe, tag, link, relate, group and move them.

LanPossible calls a device an asset in a few places, such as **Add asset** and **Saved assets**. The two words mean the same thing here.

## Segments

A segment is a named part of your network, such as Home, Lab or IoT. Every device belongs to exactly one segment. Discovery networks send new devices to the segment you pick, and the [Map](Maps) can show one segment or all of them.

To add a segment:

1. Open **Inventory**, then **Add assets or segments**.
2. Under **Add segment**, enter a **Segment name** and select **Save segment**.

Segment names must be unique. To move devices between segments, see [Moving devices to another segment](#moving-devices-to-another-segment). You can also rename a segment, or change its icon and color, from a segment shortcut on a map. See [Maps](Maps#segment-shortcuts).

## Add a device by hand

Devices you do not scan, such as a switch in a closet or a virtual machine, can be added by hand.

1. Open **Inventory**, then **Add assets or segments**.
2. Under **Add asset**, fill in:
   - **Asset name**
   - **Category**: free text. Existing categories are suggested, for example `Server` or `Printer`.
   - **Segment**
   - **Address** (optional)
   - **Runs on (for a VM or container)**: choose the host, or leave **Nothing: a device of its own**.
3. Select **Save asset**.

You can also add a device on the [Map](Maps) with **Add device**. Adding a device never scans it.

Devices you add by hand count toward the free edition's limit unless they run on another device. See [Free and Licensed](Free-and-Licensed).

## Find devices

**Inventory** lists your saved devices under **Saved assets**, with a count. Switch the view with **Grid**, **List** or **Cards**.

To narrow the list, use the search form:

- **Name or exact address**: part of a name, or a whole address.
- **Filter by tag**
- **Filter by category**
- **Filter by segment**

Select **Apply filters**. Select **Clear filters** to start over.

The **Treemap** page shows the same devices as tiles. Select a segment, then a category, to open the matching list. See [IP Addresses](IP-Addresses#treemap).

## The device page

Select a device's name to open its page. From the top it shows:

- Its icon, name and category.
- **Device UUID**: a unique ID that stays with the device. An address or MAC address is a clue about a device, never its identity.
- **Saved address**.
- **Network segment**, with **Move to another segment**.

Then these sections:

| Section | What it holds |
| --- | --- |
| **Network discovery** | Observed IP, MAC, vendor, what the device reports about itself, what it **Looks like** and why, first seen, the last port scan, and a table of open ports. **Rescan** refreshes it. |
| **Device interrogation** | SSH host key, key mapping and read results. See [Device Interrogation](Device-Interrogation). |
| **Monitoring** | Checks on this device. See [Monitoring and Notifications](Monitoring-and-Notifications). |
| **Links** | Shortcuts to an admin console, app or vendor page. |
| **Description and notes** | A description (up to 500 characters) and notes (up to 2000). |
| **Services and ports** | Discovered and hand-added services. |
| **Relationships** | What this device runs on, depends on, or connects to. |
| **Classification** | Name, category, icon, icon color, map group and tags. |
| **Remove** | **Delete device…** |

Name, category, icon, icon color and map group save by themselves. Text saves after a short pause, and a choice saves at once. A short message under the form says when it is saving or saved. If a save fails, select **Retry save**. Description and notes have their own button, **Save description and notes**.

### Links

Under **Links**, open **Add a link**, enter a **Link label** and an **HTTP or HTTPS URL**, and select **Save link**. A URL with a user name or password in it is refused. LanPossible never fetches a saved link. You open it. In the desktop app it opens in your browser. Select **Remove** next to a link to delete it.

### Services and ports

A port scan fills the list for you. Those entries show **Discovered**. To record a service yourself, open **Add a service** and fill in:

- **Port** (1 to 65535) and **Protocol** (TCP or UDP)
- **Service name** (optional)
- **Link**: **Detect from port**, **No link**, or a scheme such as `https://`. A service with a link is clickable. The scheme choices are http, https, ssh, ftp, smb and vnc.

Then select **Save service**. You can remove hand-added services but not discovered ones.

### Tags

Under **Classification**, open **Add a tag**, enter a **New tag**, and select **Save tag**. Select the **×** on a tag to remove it. Tags can be used as a filter in **Inventory**.

### Icons and colors

LanPossible suggests an icon from what the device reports and which services it answers on. Your own choice always wins and never changes later. A rescan can improve the suggestion for a device you have not edited. The **Looks like** line on the device page shows the suggestion, how sure LanPossible is, and the reasons.

Icons you can choose: device, computer, server, printer, camera, camera-dome, router, storage, switch, firewall, vm, container, internet, phone, tablet, tv, thermostat, appliance, security, doorbell, speaker, light, sensor, access-point, smart-plug.

Select the palette button beside **Icon** for an icon color. **Use theme color** clears it. A color is only decoration. It does not change how a device is classified.

## Relationships

A relationship connects two devices, from the device whose page you are on to a target. Open **Add a relationship**, choose a **Relationship type** and a **Target asset**, and select **Save relationship**. Select **Remove** next to a relationship to delete it. Removing one never deletes a device.

| Type | Meaning | Where it shows |
| --- | --- | --- |
| **Runs on** | This device is a VM or container on the target host. | Logical map. Guests are drawn with their host. |
| **Depends on** | This device needs the target. | Logical map, as a dashed line. |
| **Connected to (upstream device)** | This device connects through the target. | Network map. |
| **NAT through (host or gateway)** | This device is behind the target's address translation. | Network map, grouped with the target. |

A device cannot relate to itself, and a relationship can only be saved once. A device that **Runs on** another does not count toward the free edition's limit.

SSH reads can add relationships too. They show with their evidence on the map. See [Device Interrogation](Device-Interrogation#what-is-read). A relationship you edited or removed yourself is not changed by later reads.

You can also draw relationships on the map. See [Maps](Maps#connect-devices).

## Groups

A map group draws a box around devices on the maps, for example "Rack 1". A device belongs to at most one group.

- Choose a group in the **Map group** menu on a device page, or in the map's device inspector.
- To add, rename or remove groups, open **Map** and select **Manage groups** in the sidebar, or the groups button beside the **Map group** menu.

On the **Map groups** page, enter a name and select **Add group**. To rename, edit the name and select **Rename**. Select **Remove…** to see the group's devices. Then choose:

- **Keep these devices, ungrouped**, which is the default, or
- **Delete these devices and everything recorded about them**. This cannot be undone. It is refused while a device has a monitor, or while scans or interrogations are running. Remove the monitor, or wait.

A group name must be unique. Groups only affect how maps are drawn. They do not decide what is scanned.

## Moving devices to another segment

Moving changes which segment a device belongs to. It keeps the device's identity, facts, groups, credentials, map positions and relationships. It does not change which networks Discovery scans.

1. Open the device page and select **Move to another segment**, or use the move button in the map's device inspector.
2. Under **What to move**, choose:
   - **This device only**.
   - **This device and everything under it**. Then choose **Under it on**: **The logical map (what runs on it)** or **The network map (what connects through it)**.
   - **Everything linked to it**: every device connected by any relationship, directly or indirectly. A router or shared dependency can make this large.
3. Under **Destination**, choose a segment, or **A new segment…** and enter a **New segment name**.
4. Select **Preview**. LanPossible lists every device that would move.
5. Select **Confirm move**.

Nothing moves before you confirm. If devices or connections change after you preview, LanPossible asks you to review the move again. A move is limited to 1000 devices.

If you started the move from a map, you can undo it from that map's **Undo** button. Undo puts devices back. It does not delete a segment that the move created. See [Maps](Maps#undo-and-redo).

## Delete a device

On the device page, under **Remove**, select **Delete device…** and confirm. This deletes the device with its notes, links, services and relationships. It cannot be undone. A later scan may find the device again.
