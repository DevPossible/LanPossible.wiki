# Discovery and Scanning

This page explains discovery networks, how a scan finds and identifies devices, how to schedule scans, and how to read the results.

Only scan networks you own or are authorized to scan.

## How a scan works

For each address in the network you named, LanPossible tries the detection methods you chose. An address that answers any of them is a device. For each new device, LanPossible then reads its open TCP ports and asks the open ones what they are.

Things to know before you scan:

- A scan adds new devices and leaves known ones unchanged. It never renames a known device or changes its icon, address, ports or notes.
- Silence does not prove a device is absent. A device may not answer ping, or a method may not work across routers or VPNs. The scan notes say when this applies.
- LanPossible only probes the addresses of the network you configured. It does not open VPN connections, so this computer needs a route to the network.
- A scan sends no credentials. Reading a host over SSH is a separate step. See [Device Interrogation](Device-Interrogation).

## Discovery networks

A discovery network is one scope to scan: a name, an IPv4 range, the segment new devices go to, the detection methods, a port profile and a schedule. Make one for each LAN, IoT network or VPN you want to scan.

Open **Discovery**. Each network has a card showing its **Range**, **Schedule**, **Detection**, **Ports**, **Interrogation**, **Host keys** and **Last scan**.

### Add or edit a network

Open **Add a discovery network**. To change an existing network, select **Edit** on its card.

| Field | What it means |
| --- | --- |
| **Network name** | Up to 100 characters. Each network needs its own name. |
| **IPv4 network** | CIDR notation, such as `192.168.1.0/24`. From /20 to /32, so at most 4096 addresses. It must be a unicast IPv4 network. |
| **Add new devices to segment** | The segment that receives new devices. Make a segment first, in [Inventory](Inventory#segments). |
| **Detection methods** | See below. Choose at least one. |
| **Port scan for new devices** | **Common TCP services** or **All TCP ports (slower)**. |
| **Schedule** | How often to scan on its own. See below. |
| **Interrogate detected devices after each scan** | Starts a read-only SSH read of detected devices that have a usable key. See [Device Interrogation](Device-Interrogation). |
| **Enable this network** | Untick to pause the network. A paused network shows **Paused** and cannot be scanned. |

Select **Save network**. Selecting **Remove** on a card deletes the network and its scan history. The devices it found stay in the inventory.

### Detection methods

| Label | What it does |
| --- | --- |
| **Ping (ICMP echo)** | Sends a ping to each address. |
| **TCP responses** | Tries ports 22, 80, 443, 445, 2222, 3389, 5985, 5986 and 8080. A refusal counts too, because something answered. |
| **ARP / local neighbors** | Reads this computer's neighbor (ARP) table for the MAC address of devices that answered. It only adds a MAC to an address that answered another method. |
| **SSDP (UDP)** | Asks the address directly with an SSDP search. If it answers, LanPossible reads the device description it points to (only when that description is on the same device) for the manufacturer, model and name. |
| **mDNS / DNS-SD (UDP)** | Asks the address directly for the services it advertises, its model, manufacturer and name. |
| **NetBIOS name and MAC (UDP 137)** | Asks for a Windows-style name and MAC address. |

Notes:

- A device does not have to answer ping to be found.
- MAC addresses are only visible on this computer's own network, not across routers or VPNs.
- mDNS is asked address by address, so devices that only answer multicast are not seen this way.
- If ping or ARP data is not available on your system, the scan says so and still runs the other methods. On Linux, ping works without extra privileges only where the system's `ping_group_range` setting allows it.

### Port scan profiles

| Choice | What LanPossible does |
| --- | --- |
| **Common TCP services** | Tries 47 common TCP ports. A device gets up to 1 minute. |
| **All TCP ports (slower)** | Tries ports 1 to 65535. A device gets up to 5 minutes. |

LanPossible only opens TCP connections. It does not scan UDP ports. For open web ports it asks for the front page, and records the page title, the realm of any login prompt and the name on the TLS certificate. Those help identify the device. For SSH ports it reads the banner. Port 9100 (raw printing) is never sent any data, because anything written to it would come out of the printer.

A port the service answered for is marked **Service answered**. A port that only has the usual name for its number is marked **Usual name for the port**. If a port scan runs out of time, the results are marked partial.

### Schedules

The **Schedule** menu offers **Manual scans only**, **Every 15 minutes**, **Every hour**, **Every 6 hours**, **Every day**, **Every week** and **Custom interval**. A custom interval is 60 to 604800 seconds.

A scheduled scan works like **Scan now**. If LanPossible is closed when a scan is due, it does not catch up on the missed scans. For a scheduled scan, the desktop app has to be running, or the container up.

### Gateway routing

When you edit an existing network, a **Gateway routing** section appears below the form. Choose the **Gateway** (a device with an address) and, optionally, an **Internet** device, then select **Save gateway**. The Network map then draws the network's devices below their gateway, and the Internet device above it. Connections you made or removed yourself stay as they are. To add an Internet device, add a device with the category `Internet` or `WAN`. Select **Remove gateway** to undo it. See [Maps](Maps#network-and-logical-maps).

## Run a scan

On a network's card, select **Scan now**. The scan page opens. To find it again later, open **Activity** and select the scan under **Scans**.

- Only one scan of a network runs at a time. If one is already queued or running, you get "a scan of this network is already queued or running".
- Up to two scans run at once, and up to four devices are read at once in a scan.
- A scan stops after one hour.
- **Cancel scan** on the scan page stops it. Devices saved so far stay.
- If LanPossible stops during a scan, the scan ends as **Partial** with a note to start another.

### Scan states

| State | Meaning |
| --- | --- |
| **Queued** | Waiting for a free slot. |
| **Running** | In progress. |
| **Completed** | Finished. |
| **Partial** | Finished, but something limited it: a method could not run, a port scan ran out of time, or interrogations were still running. Read the notes. |
| **Canceled** | Stopped on request, out of time, or its network was changed. Saved devices are as they were. |
| **Failed** | The scan failed. Saved devices are as they were. |

### Reading the results

The scan page shows the network, the range, and counts: found, new, and unchanged. If more devices answered than the free edition holds, it also shows how many were over the limit. See [Free and Licensed](Free-and-Licensed).

Under **Detected addresses**, each row has a **Result**:

| Result | Meaning |
| --- | --- |
| **New device** | Not seen before. LanPossible saved it, with its ports and services. |
| **Known · unchanged** | A device you already have. Nothing about it changed. |
| **Identity review** | LanPossible cannot be sure which device this is. It waits for you. |
| **Not added · free edition is full** | The free edition's limit was reached, so the device was not saved. |

The **Evidence** column says which methods answered, for example `TCP: 22: connection accepted`.

### Identity review

A MAC address does not prove which device you are looking at, because addresses move and MAC addresses can be copied. LanPossible asks you when:

- an address already belongs to a known device but the evidence does not match,
- the MAC address already belongs to another device, or
- the only evidence is weak, such as an ARP reply or a refused connection, which a router can give on another device's behalf.

On the scan page, a row marked **Identity review** has a menu. Choose **A new, separate device**, or pick one of your saved devices, then select **Confirm**.

### Rescan one device

To refresh one device's ports and services, open the device in **Inventory** and select **Rescan** under **Network discovery**, or use **Rescan device** in the map. This also asks the device again what it says about itself. A rescan keeps the device's name, address and everything you entered. It is disabled when the device was not found by an enabled network.

## Interrogating hosts after a scan

When **Interrogate detected devices after each scan** is on, a scan ends by reading devices that have a mapped key, or that have a trusted SSH host key, over SSH. The scan finishes when those reads have. Progress shows as a second bar.

On a network's card:

- **Interrogate SSH hosts** reads the SSH hosts found by the last scans, using what is already set up.
- **Trust new host keys** (a switch) trusts the SSH host key of every SSH device the scans have found, now and after each scan. Turning it on shows a warning: LanPossible trusts whatever answers at that moment, so a device pretending to be another would be trusted too. On a network you control that is usually fine. To check each one, leave it off and trust devices one at a time on their pages.

Details are on [Device Interrogation](Device-Interrogation).

## Scan history

Open **Activity**, then the **Scans** tab, to see every scan, newest first, with its state, trigger (**Manual** or **Scheduled**), and counts. The **Host interrogation** tab shows the reads and key scans.
