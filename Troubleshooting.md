# Troubleshooting

This page lists common problems, the messages LanPossible shows for them, and how to get help.

## Desktop app

| Problem | Cause and fix |
| --- | --- |
| The Windows installer says "A newer version of LanPossible is already installed." | You are installing an older version over a newer one. Download the latest release. |
| The window is blank or does not open on Windows 10. | LanPossible draws its window with Microsoft WebView2. The installer adds it if it is missing. Run the installer again, or install the WebView2 runtime from Microsoft. |
| The app will not start on Linux, or `apt`/`dnf` reports missing packages. | LanPossible needs GTK 4 and WebKitGTK 6.0. Install with `sudo apt install ./LanPossible-Debian-amd64.deb` or `sudo dnf install ./LanPossible-Fedora-x86_64.rpm`, so the package manager fetches them. Debian 13 and Ubuntu 24.04 are the oldest supported releases. |
| **Minimize to the notification area** is disabled. | Your desktop shows no notification-area icons. On GNOME, install the AppIndicator extension. |
| Starting the app a second time shows no new window. | Only one copy runs. The open window is brought to the front. |
| The **Update to x.y.z** button does not install by itself, and the dialog shows **Open downloads**. | This copy was not installed from the MSI, `.deb` or `.rpm`. Download the file from [Releases](https://github.com/DevPossible/LanPossible/releases/latest) and install it. |
| An update says it was canceled. | You closed the administrator or password prompt. Nothing changed. Try again and approve it. |

## Container sign-in

| Message or problem | Cause and fix |
| --- | --- |
| I cannot find the setup code. | Run `docker logs lanpossible`. Look for `first run: open the web page and enter setup code`. |
| That setup code is not the one in the server log | The code is 12 characters. Copy it from the log without spaces. A new code is made each time the server starts without an account. |
| This server is already set up | An account exists. Use **Sign in**. |
| Use a password of at least 12 characters | Make the password longer. |
| Too many tries; wait a minute | Sign-in and setup allow 10 tries per minute from one address. Wait, then try again. |
| Wrong user name or password | Check both. LanPossible does not say which was wrong. |
| Sign in again | Your session ended. Sessions last 8 hours and end when the server restarts. |
| `server: ... account.json is damaged` in the log, and the server will not start | The account file is unreadable. A damaged file stops the server instead of reopening setup. Restore the file from a backup, or see the next row. |
| I forgot the password. | LanPossible has no reset page. The account is kept in `account.json` in the data volume. If you control the server and accept making a new account, stop the container, delete `account.json` from the volume, and start the container again. The log prints a new setup code. Your inventory and other data are untouched. Anyone with access to the volume can do this, so protect it. |

## Container network and certificate

| Problem | Cause and fix |
| --- | --- |
| The browser warns about the certificate. | Without your own certificate, the server makes one for itself. Compare the fingerprint in the browser with `certificate SHA-256 fingerprint:` in the log, then continue. Or supply your own. See [Installing](Installing#using-your-own-certificate). |
| The browser says the certificate does not match the name. | The self-made certificate names `localhost`, `127.0.0.1`, `::1` and the container's host name. Use one of those, or supply a certificate for the name you use. |
| The server stops with "give both a certificate and its key, or neither". | Set both `LANP_TLS_CERT` and `LANP_TLS_KEY`, or neither. |
| The server stops with an error about the certificate files. | The paths are wrong, or the container's user (ID 65532) cannot read them. Check the mount and the file permissions. |
| The certificate expired. | The self-made certificate is valid for two years. Stop the container, delete `certificate.pem` and `certificate-key.pem` from the data volume, and start it again. A new one is made. |
| I cannot reach the server from another computer. | By default it is published to this computer only (`127.0.0.1`). See [Reaching the server from other computers](Installing#reaching-the-server-from-other-computers). |
| The container cannot save data. | A folder you mounted at `/data` must be writable by the container's user (ID 65532). A named volume works without changes. |

## Discovery and scanning

| Message or problem | Cause and fix |
| --- | --- |
| Create a segment before adding a discovery network. | Discovery needs a segment to put devices in. Add one in **Inventory**. |
| Use an IPv4 network from /20 to /32, such as 192.168.1.0/24 | Discovery supports IPv4 only, with at most 4096 addresses. Split a larger network into several discovery networks. |
| Discovery needs a unicast IPv4 network | The range cannot start with 0 or be multicast. |
| A network with that name already exists | Network names must be unique. |
| Choose at least one detection method | Tick at least one box under **Detection methods**. |
| Enter an interval of 60 to 604800 seconds, or 0 to scan only when asked | Fix the **Interval in seconds**. |
| This network was changed elsewhere; reload before saving | Another window changed it. Reload the page and edit again. |
| A scan of this network is already queued or running | Wait for it, or cancel it from the scan page. |
| **Scan now** is disabled. | The network is paused. Edit it and tick **Enable this network**. |
| The scan finished as **Partial**. | A method could not run, a port scan ran out of time, or reads were still going. Read the notes on the scan page. |
| Ping is not available to this program on this system; other methods ran. | LanPossible could not send ping. On Linux, ping needs the system's `ping_group_range` setting to allow it. The other methods still run. |
| Neighbor (ARP) data is not available on this system. | LanPossible could not read the ARP table, so MAC addresses may be missing. |
| MAC addresses are only visible on this computer's own network, not across routers or VPNs. | This is expected for devices behind a router. A device's MAC address stays unavailable. |
| mDNS is asked address by address; devices that only answer multicast are not seen this way. | Some devices that only answer multicast are not found. Other methods may still find them. |
| `TCP`, `SSDP` or another method "has route or system limits ... silent addresses are not proof of absence" | Something limited that method, such as a firewall or a missing route. Silent addresses prove nothing. |
| A device I know is on the network was not found. | It may block ping and the TCP ports used for detection, or it is on another network or VLAN. Add detection methods, or check your route to it. |
| The port scan ran out of time; the results are partial. | Use **Rescan** on that device later, or choose **Common TCP services**. A full scan allows 5 minutes per device. |
| LanPossible stopped during this scan. Start another to continue. | The app was closed while the scan ran. Scan again. |
| The scan was canceled, ran out of time, or its network changed. Saved devices are as they were. | The scan was canceled, hit the one-hour limit, or you edited the network while it ran. |
| The scan failed. Saved devices are as they were. | Try again. If it keeps failing, contact support. |
| The free edition holds 30 devices | See [Free and Licensed](Free-and-Licensed). |
| This device cannot be rescanned: discover it in an enabled network first | The device was added by hand, or its network is paused or gone. |
| The device is outside this network | The network's range no longer includes the device's address. |
| That address has already been dealt with | The identity review was already answered. Reload the scan page. |

## Inventory, groups and maps

| Message or problem | Cause and fix |
| --- | --- |
| A segment with that name already exists | Segment names are unique. |
| Choose an existing segment, or choose an existing host | The segment or host was removed. Reload the page. |
| That port and protocol are already saved for this device | The service is already listed. |
| Enter an HTTP or HTTPS URL without embedded credentials | Remove the user name and password from the link. |
| That relationship is already saved, or a device no longer exists | The same relationship exists, or the device was deleted. |
| Choose two different devices and a relationship type | A device cannot relate to itself. |
| A group with that name already exists | Group names are unique. |
| Wait for scans to finish, or cancel them, before deleting devices | You asked to delete a group's devices while a scan or read was running. |
| A selected device is monitored. Remove its monitor before deleting it | Remove the device's monitor first. |
| The group changed. Review its devices before removing it | Reopen **Remove…** so you confirm the current devices. |
| Devices or connections changed. Review the move again | Select **Preview** again, then **Confirm move**. |
| Choose up to 1000 devices to move | Move in smaller batches. |
| That range is not inside the network, or overlaps another range | Fix the range in the **IP addresses** page. See [IP Addresses](IP-Addresses). |
| "Refresh Map before editing this device." | The map is out of date. Reload the page. |
| The map is empty. | The segment has no devices. Add one, or run a scan. Choose **All segments** to see everything. |
| Map **Undo** reports a conflict. | The same item changed elsewhere. Nothing was changed. Reload the map. |

## Interrogation and the KeyRing

| Message or problem | Cause and fix |
| --- | --- |
| Using keys from the SSH agent is switched off. Turn it on on the KeyRing page. | Switch on the source in **KeyRing > Local System SSH**. If the server's owner forced it off, it says so. |
| LanPossible's own credential store is switched off. Turn it on on the KeyRing page, or use an SSH agent key. | Switch on **Store passwords and keys in LanPossible** in **KeyRing > LanPossible**. |
| Could not connect to the SSH agent | The agent is not running. Turn on the SSH agent in your password manager, or start the system agent (on Windows, the OpenSSH Authentication Agent service), then select **Look again**. A container usually has no agent. |
| The SSH agent did not sign: it is not running, no longer has the key, or the request was not approved. | Start the agent, make sure it holds the key, and approve the prompt in time. |
| Trust this device's SSH host key first, or trust this device's SSH host key before trying credentials | Select **Read host key**, check the fingerprint, and select **Trust**. See [Device Interrogation](Device-Interrogation#trust-a-hosts-ssh-key). |
| No scan has identified SSH on that port | Scan the device first. LanPossible only offers a key to a port a scan identified as SSH. |
| No key allows key scan: switch on Allow in key scan for a key on the KeyRing page | Turn on **Allow in key scan** for at least one key. |
| Choose keys that are switched on; passwords are never tried | Key scans only use keys that are on. Passwords need a mapping made by hand. |
| The server key did not match the trusted fingerprint. | The host's SSH key changed, or another machine answered at the address. Find out why before trusting a new key. |
| The server rejected the credential. | The account does not accept that key or password. Add the right account under **Accounts to try**, or authorize the key on the host. |
| The host did not answer in time. | The host is down, busy, or a firewall blocks the port. |
| The host answered with something unexpected. | The collector could not run on the host. |
| Set an account on the host profile or its credential | Enter an **Account** for the mapping or the credential. |
| This profile is for another device, or the device no longer has that service at its address | The device's address or service changed. Rescan it, then map the key again. |
| The saved credential cannot be decrypted with this installation's key | `keyring.key` does not match the database. Restore the matching file, or enter the credential again. |
| The credential key in … cannot be used; restore it with the database it belongs to | The key file is damaged or belongs to another database, or a Windows copy was moved to another account or computer. |
| The private key or its passphrase is invalid | Check the key and its passphrase. |
| A password credential needs an account and a password | Fill in both fields. |
| An ASUS router is read with a password credential | Use a credential of type **Password (an ASUS router)**. |
| List at most eight accounts | Shorten **Accounts to try**. Each account is another sign-in attempt per key. |
| "…" is not a user name | **Accounts to try** only accepts letters, digits, dot, underscore, hyphen and @. |
| Host facts were collected; the topology was invalid and was not applied. | The host's report did not fit LanPossible's limits. The basic facts were kept. |

## Monitoring and notifications

| Message or problem | Cause and fix |
| --- | --- |
| Enter an IP address and TCP port, such as 192.168.1.10:22 | A reachability monitor needs an IP address and a port, not a name. |
| Enter an https:// URL without a user name, query or fragment | An HTTPS monitor needs a plain `https://` URL. |
| Check every 5 to 86400 seconds | Fix **Seconds between checks**. |
| That check is already saved, or the device no longer exists | The device already has that monitor. |
| An HTTPS monitor stays at its old state and says "Check failed". | The certificate is not valid, the request timed out, or the answer was not 2xx or 5xx. HTTPS checks verify certificates and do not follow redirects. |
| Email is refused. | The mail server must offer STARTTLS with a valid certificate. LanPossible sends nothing otherwise. |
| Enter a mail server, port, and one plain sender and recipient address | Use addresses like `alerts@example.com`, without display names. |
| Enter the numeric chat ID, or enter the bot token as Telegram gave it | Check the chat ID and bot token. |
| Enter the one device ID to send to | Pushbullet needs one device ID. |
| Enter the password or token | Telegram, Pushbullet and email with a user name need their secret. |
| Nothing is sent about an event. | Channels only send events from after they are on, and only the events listed on [Monitoring and Notifications](Monitoring-and-Notifications#notifications). Reachability changes are never sent. |

## AI agents

| Problem | Cause and fix |
| --- | --- |
| An agent gets 401 "an agent token is required". | The token is missing, wrong, or was replaced. Make a new one in **Settings**. |
| A tool says "this agent credential is read-only". | The grant is read-only. For full access, turn off **Read only** and make a new token (container), or change the configuration (desktop). |
| An agent cannot verify the certificate. | It must trust the server's certificate. See [AI Agents (MCP)](AI-Agents-MCP). |
| A desktop agent cannot start LanPossible. | Check the path to the program in your agent's configuration. **Settings** shows the right one. |

## Getting help

Email **support@devpossible.com**, or open the About dialog (the **i** in a circle in the top bar) and select **Email support**.

Please include:

- The LanPossible version, shown next to the name in the top bar and in the About dialog.
- Your operating system, and whether you use the desktop app or the container.
- What you did, what you expected, and what happened, including the exact message.
- For a container problem, the last lines of `docker logs lanpossible`.

**Never send your license key, passwords, SSH keys or tokens to support, and never post them in a public place.** Support never needs them. If a message, a log or a screenshot contains one, remove it first. If you shared a token or key by mistake, replace it: make a new agent token, remove and re-enter the credential, or release and re-activate the license from the [customer portal](https://polar.sh/devpossible/portal).
