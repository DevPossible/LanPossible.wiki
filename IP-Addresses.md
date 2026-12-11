# IP Addresses

This page covers the **IP addresses** page, where you plan address ranges and see which devices use them, and the **Treemap** page, which counts devices by segment and category.

## The address plan

**IP addresses** shows which addresses in each network are in use, grouped by ranges you define. It reads the addresses saved on your devices. It does not scan anything, and its networks are separate from your discovery networks.

A device appears here when its saved address is an IP address. Add descriptions, notes and services on each device's page, and they show in the table. See [Inventory](Inventory#the-device-page).

### Set up networks and ranges

1. Open **IP addresses**, then the **Configure** tab.
2. Under **Add network**, enter a **Network name** and a **Subnet or range**, for example `192.168.1.0/24`. Select **Save network**.
3. Under that network, add ranges inside it. Enter a **Range label**, such as `DHCP pool` or `Servers`, and a **Subnet or range**. Select **Add range**.

Accepted forms for a subnet or range:

| Form | Example |
| --- | --- |
| Subnet | `192.168.1.0/24` |
| First-last range | `192.168.1.100-192.168.1.199` |
| One address | `192.168.1.10` |

A range must lie inside its network, and ranges in one network must not overlap. Network names must be unique. Select **Remove** beside a range to delete it, or **Remove network and its ranges** to delete a network. Removing a plan entry never deletes a device.

### Read the plan

Each network has a tab. A tab shows the network's range and how many addresses are in use, then one table for each range you defined, and a table for **Not in a defined range** (or **All addresses**) for the rest.

Each table has these columns:

| Column | What it shows |
| --- | --- |
| **IP address** | The device's saved address. |
| **Name / hostname** | The device name, linking to its page. |
| **Description** | The device's description. |
| **Notes** | A note icon if the device has notes. Hover over it to read them. |
| **Services / ports** | The device's services. A service with a link opens it. |

The **Unassigned** tab, or **All addresses** when you have no networks yet, lists addresses that fall in none of your networks.

## Treemap

**Treemap** counts your devices as tiles. The area of a tile matches the number of devices. Colors only tell tiles apart. They do not show health or capacity.

1. Open **Treemap**. Each tile is a segment.
2. Select a segment to see its categories as tiles.
3. Select a category to open the matching devices in [Inventory](Inventory#find-devices).

**All segments** returns to the top. **Browse groups as a list** shows the same counts as a text list.
