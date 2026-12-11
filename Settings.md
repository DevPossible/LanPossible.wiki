# Settings

This page lists every setting in LanPossible and where to find it. Open **Settings** in the **Operate** group for the main ones.

## The Settings page

The page has these sections, from top to bottom.

### Window

Desktop app only.

| Setting | What it does |
| --- | --- |
| **Minimize to the notification area** | Minimizing the window hides it, and an icon appears in the notification area. Select the icon to bring the window back. Its menu has **Open LanPossible** and **Quit**. |

If your desktop shows no notification-area icons, the switch is disabled and a note explains why. On GNOME, install the AppIndicator extension. A minimized window is never hidden when there is no icon to bring it back from.

While the window is hidden, LanPossible keeps running, so scheduled scans and monitors continue.

### Notifications

Four channels: **Webhook**, **Email**, **Telegram** and **Pushbullet**. All are off until you set them up. See [Monitoring and Notifications](Monitoring-and-Notifications#notifications).

### Agent access (MCP)

Lets an AI agent use your inventory. Off until you set it up. On the desktop it shows the configuration to copy. On the container it makes and removes a token. See [AI Agents (MCP)](AI-Agents-MCP).

### License

On the free edition it says "Free edition: up to 30 devices. VMs and containers do not count." and shows a **License key** field with **Activate**, plus **Buy a license**. With a license it shows the plan and a shortened form of the key, and **Remove license from this computer**. See [Free and Licensed](Free-and-Licensed).

## Settings on other pages

Some settings live next to the thing they control.

| Setting | Where | See |
| --- | --- | --- |
| Discovery networks: range, segment, detection methods, port profile, schedule, interrogation, trust of new host keys, gateway | **Discovery** | [Discovery and Scanning](Discovery-and-Scanning) |
| Which keys LanPossible may use, where they come from, the accounts a key scan tries | **KeyRing** | [Device Interrogation](Device-Interrogation) |
| Key mappings and host keys of one device | The device's page, **Device interrogation** | [Device Interrogation](Device-Interrogation) |
| Monitors of one device | The device's page, **Monitoring** | [Monitoring and Notifications](Monitoring-and-Notifications) |
| Address plan networks and ranges | **IP addresses**, **Configure** | [IP Addresses](IP-Addresses) |
| Map groups | **Map**, **Manage groups** | [Inventory](Inventory#groups) |
| Map mode, presentation and segment | The navigation under **Map** | [Maps](Maps) |

## Server settings

The container is configured with environment variables, for example the port, your own certificate, and switching off credential sources. They are listed under [Environment variables](Installing#environment-variables).

On a server, the top bar also has **Sign out**.

## The About dialog

The About button (an **i** in a circle) in the top bar opens a dialog with the version, a link to the product page, **LanPossible on GitHub**, and the support address with **Email support**. On the desktop it also tells you whether an update is available. On a server it reminds you that updating means pulling the newest container image. **Third-party licenses and source code** lists the notices for the open-source components LanPossible includes.

The help button (a question mark in a circle) opens this wiki.
