# Getting Started

This page takes you from a fresh install to your first scan and your first look at the map.

## Open LanPossible

**Desktop app.** Start LanPossible from the Start menu (Windows) or your application menu (Linux). There is no sign-in. The window opens on the **Map** page, which is empty until you add devices.

**Container.** Open `https://localhost:8443` (or the address you published). The first time, the page is titled **Set up LanPossible**:

1. Enter the **Setup code** from the server log (`docker logs lanpossible`).
2. Enter a **User name**.
3. Enter a **Password** of at least 12 characters.
4. Select **Create account**.

After that, the page is titled **Sign in**. A sign-in lasts 8 hours or until the server restarts. Select **Sign out** in the top bar to end it. If you forget the password, see [Troubleshooting](Troubleshooting#container-sign-in).

## Find your way around

The navigation on the left has two groups. Use the menu button at the top left to hide or show it.

| Group | Page | What it is for |
| --- | --- | --- |
| Explore | **Map** | See devices and how they connect. See [Maps](Maps). |
| Explore | **Inventory** | Segments, devices and their details. See [Inventory](Inventory). |
| Explore | **IP addresses** | Plan address ranges. See [IP Addresses](IP-Addresses). |
| Explore | **Treemap** | See how many devices each segment and category holds. |
| Operate | **Discovery** | Scan your networks. See [Discovery and Scanning](Discovery-and-Scanning). |
| Operate | **Activity** | Scan history, host interrogation, monitors and events. See [Monitoring and Notifications](Monitoring-and-Notifications). |
| Operate | **KeyRing** | The keys LanPossible uses to read your hosts. See [Device Interrogation](Device-Interrogation). |
| Operate | **Settings** | Notifications, agent access and your license. See [Settings](Settings). |

The top bar also holds the help button (a question mark in a circle) and the About button (an **i** in a circle). On the free edition it shows an **Upgrade** button. See [Free and Licensed](Free-and-Licensed).

## Your first scan

Only scan networks you own or are authorized to scan.

### 1. Make a segment

A segment is a named part of your network that devices belong to, such as Home, Lab or IoT. Discovery needs one to put new devices in.

1. Open **Inventory**.
2. Open **Add assets or segments**. It is already open when you have no segments.
3. Under **Add segment**, enter a **Segment name**, for example `Home`, and select **Save segment**.

### 2. Add a discovery network

1. Open **Discovery**.
2. Open **Add a discovery network**.
3. Fill in the form:
   - **Network name**: for example `Home`.
   - **IPv4 network**: your network in CIDR form, for example `192.168.1.0/24`. LanPossible accepts /20 to /32. This computer needs a route to the network.
   - **Add new devices to segment**: choose the segment you made.
   - **Detection methods**: leave them all ticked for your first scan.
   - **Port scan for new devices**: leave **Common TCP services**.
   - **Schedule**: leave **Manual scans only**.
   - Leave **Enable this network** ticked.
4. Select **Save network**.

If you are not sure of your network range, look at your computer's IP address and subnet mask. `192.168.1.0/24` covers addresses `192.168.1.1` to `192.168.1.254`.

### 3. Scan

1. On the network's card, select **Scan now**.
2. The scan page opens. It shows a progress bar and, under **Detected addresses**, a table with the **Address**, **MAC**, **Evidence**, **Result** and **Device** of each answer.
3. Wait until the state changes from **Running** to **Completed**. A **Partial** scan finished, but something limited it. Read the notes under the heading.

New devices appear in **Inventory** and on the **Map**. A device is named after what it reports about itself. If it reports nothing, it is named `Device` followed by its address.

Rows marked **Identity review** wait for you. See [Discovery and Scanning](Discovery-and-Scanning#identity-review).

### 4. Look at what you found

- Open **Inventory** and select a device to see its address, MAC, open ports and services.
- Open **Map** to see devices drawn in the segment. See [Maps](Maps).

## Free edition limit

The free edition holds 30 top-level devices. Virtual machines and containers that run on a device do not count. If your scan finds more, the extra devices are not saved, and the scan says how many were over the limit. See [Free and Licensed](Free-and-Licensed).

## What to do next

- Give devices better names, tags and notes in [Inventory](Inventory).
- Set a schedule so LanPossible rescans for new devices: [Discovery and Scanning](Discovery-and-Scanning#schedules).
- Let LanPossible read your Linux and Windows hosts over SSH to learn what runs on them: [Device Interrogation](Device-Interrogation).
- Watch a service and get told when it fails: [Monitoring and Notifications](Monitoring-and-Notifications).
