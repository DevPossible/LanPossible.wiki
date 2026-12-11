# Maps

This page explains the Map page: the Network and Logical maps, the Graphic and Card views, and how to arrange, connect, edit and undo.

## Open the map

**Map** is the first page of the app. It draws your devices as a graph you can pan, zoom and rearrange. When a segment has no devices, it says "No devices in this view. Add a device or configure discovery."

Under **Map** in the left navigation you find these choices:

| Choice | Options | Effect |
| --- | --- | --- |
| **Segment** | **All segments**, or one segment | Which devices to draw. |
| Mapping mode | **Network** or **Logical** | Which relationships to draw. The default is **Logical**. |
| Map presentation | **Graphic** or **Card** | How each device looks. The default is **Graphic**. |
| **Manage segments** | | Opens [Inventory](Inventory#segments), where you add segments. |
| **Manage groups** | | Opens the groups page. See [Inventory](Inventory#groups). |

If the navigation is hidden, use the menu button at the top left of the window.

### Network and Logical maps

The two maps show different relationships. A device can be on both.

| Map | Draws | Relationship types |
| --- | --- | --- |
| **Logical** | What runs on and depends on what. Guests are drawn inside their host. | **Runs on**, **Depends on** (dashed) |
| **Network** | Recorded upstream and NAT connections, from the Internet down through a gateway to its devices. | **Connected to**, **NAT through** |

The Network map only draws connections that are recorded. Sharing a segment or an address does not draw a line. These lines describe routing, not physical switch wiring. To draw devices below a gateway automatically, set a gateway on the discovery network. See [Discovery and Scanning](Discovery-and-Scanning#gateway-routing).

If a relationship belongs to the other map, switch **Network** and **Logical** to see it.

### Graphic and Card

**Graphic** draws each device as an icon. **Card** draws each device as a card with its name, address and network, host and MAC where known, tags, saved links and observed services. A card's footer links to the device page. Both views use the same graph and the same saved positions.

## Move around the map

- **Pan**: drag the background, or use the **Pan left**, **Pan right**, **Pan up** and **Pan down** buttons.
- **Zoom**: use the mouse wheel or touch gestures, or the **Zoom in** and **Zoom out** buttons.
- **Fit all**: shows the whole visible graph.
- **Back to full map**: appears after you drill into part of the map.
- **Map details** (bottom of the map): explains the current map, lists the relationship types, and gives **Browse devices** and **Browse segment shortcuts**, which let you select items without a mouse. It also lists **Connections leaving this view**, for relationships that reach another segment.

The toolbar buttons have tooltips. With the keyboard, move between them with the arrow keys, Home and End.

### Drill in

Select a device and use these buttons in its inspector. They only change what you see, not your data:

- **Show child devices**: shows a host and the devices it contains.
- **Show connected devices**: shows the device's direct neighbors.

Double-click a host to drill into it, or an ordinary device to see its connections. Select **Back to full map** to return.

## Inspect and edit a device

Select a device to open the inspector. It shows the device's **UUID**, **Address**, **MAC** and **Reported hostname**, its **Relationships**, and its **Open ports and services**. Its buttons are:

| Button | What it does |
| --- | --- |
| **Full details** | Opens the device page. |
| **Move to another segment** | Starts a move. See [Inventory](Inventory#moving-devices-to-another-segment). |
| **Rescan device** | Refreshes its ports and services. It is disabled with an explanation if no enabled discovery network covers the device. |
| **Show child devices** | Drills into a host. |
| **Show connected devices** | Drills into neighbors. |

Under **Edit device** you can change **Name**, **Category**, the icon, the icon color and the **Group**. These save by themselves.

### Add a device

Select **Add device** in the toolbar, enter a **Name**, **Category** and **Segment**, and select **Add device**. This adds a record. It does not scan anything.

## Connect devices

1. Select **Connect devices** in the toolbar.
2. Draw a line from one device to another, or select a source and then a target. You can also choose **From** and **To** in the inspector.
3. Choose the **Relationship** type: **Runs on**, **Depends on**, **Connected to** or **NAT through**.
4. Select **Save link**.

Drawing a line alone saves nothing until you select **Save link**. In **Logical**, a new link starts as **Depends on**. In **Network**, it starts as **Connected to**.

To change or remove a link, select the line, change **From**, **Relationship** or **To**, and select **Save link**, or select **Remove link**. Removing a link never deletes a device. The relationship types are explained under [Inventory](Inventory#relationships).

A connection you edit or remove yourself is yours. Later SSH reads do not recreate or replace it.

## Arrange and save the layout

- Drag devices to place them. The status line says **Layout changed. Save layout to keep it.**
- **Arrange devices** lays the map out for you. **Logical** puts each host above its guests. **Network** keeps the Internet above the gateway and the devices below.
- **Save layout** keeps the positions. It stays disabled until something changes.

Positions are saved per map: **Network** and **Logical** keep separate layouts. **Graphic** and **Card** share the same one. Saving a layout, device or link keeps your current zoom and pan. Devices nobody has placed start in rows below the placed ones. If devices overlap, Map separates them and says so, and the change is undoable.

## Undo and redo

Use **Undo** and **Redo** in the toolbar, or the keyboard: Ctrl+Z to undo, and Ctrl+Y or Ctrl+Shift+Z to redo (Command instead of Ctrl on a Mac). Text fields keep their normal editing shortcuts.

Undo covers device name, category, icon and group changes, links you added, changed or removed, positions you dragged, **Arrange devices**, and moves to another segment started from this map. It does not cover adding a device or editing the inventory elsewhere.

- History keeps up to 50 steps for each map in your current browser tab or window. Closing it ends the history.
- If someone changed the same item elsewhere, undo says so and changes nothing.
- Undo never rewrites what scans observed, such as a device's UUID, MAC address, IP address or ports.

## Segment shortcuts

A segment shortcut is an icon on a map that opens another segment. It is not a device.

1. Select **Add segment shortcut** in the toolbar.
2. Choose a **Segment** and select **Add shortcut**.
3. Double-click the shortcut, or select it and choose **Open segment**, to go to that segment.

Select a shortcut to change its **Name**, icon and color. These apply to the segment everywhere it appears. **Remove shortcut from this map** removes only the shortcut. The segment and its devices stay. Drag shortcuts and use **Save layout** to keep their positions.

## Groups on the map

Groups draw as boxes around their devices on both maps. Assign a device to a group in its inspector under **Group**, and manage groups with **Manage groups**. See [Inventory](Inventory#groups).

## Learned connections

When an SSH read of a host reports its gateway and the virtual machines and containers it runs, LanPossible adds **Runs on**, **NAT through** and **Connected to** links for devices it can match uniquely. Selecting such a link shows the evidence and when it was observed. Missing tools or permissions on the host leave a note in the host's **Learned topology** section. A host that reports no guests is not proof it has none. See [Device Interrogation](Device-Interrogation#what-is-read).

Opening the map never starts a scan or a read.
