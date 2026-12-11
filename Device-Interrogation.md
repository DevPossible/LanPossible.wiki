# Device Interrogation

This page explains how LanPossible signs in to your hosts over SSH to learn what they run: the KeyRing, host keys, key scans, what is read, and how saved credentials are protected.

A scan only finds a device and its open ports. Interrogation goes further. LanPossible signs in with a key or password you provide, runs a read-only collector, and learns the host's name, operating system and architecture, its default route, and the virtual machines and containers it runs.

## Read-only, by design

- The collectors only read. They do not change settings, install software or write files on the host.
- No key is offered to a host until you have trusted that host's SSH host key.
- Passwords are never tried automatically. A key scan only tries keys.
- A host may answer with at most 128 KiB, and a read times out after about 15 seconds (longer when an agent waits for your approval).
- Saved passwords, keys and tokens are never shown again in the app and are never given to an AI agent.

Only interrogate hosts you own or are authorized to sign in to.

## The pieces

| Piece | What it is |
| --- | --- |
| **KeyRing** | The page where you choose which keys LanPossible may use. |
| Credential source | Where a key comes from: the system's SSH agent, or LanPossible's own encrypted store. |
| Host key | The host's own SSH identity. You trust it once per device and port. |
| Key mapping | Which key and account a device's SSH port uses. |
| Key scan | A search that tries your keys on a device and maps the one that works. |
| Interrogation | A read of one device with its mapped key. |

## The KeyRing page

Open **KeyRing** in the **Operate** group. It has two tabs, one for each source. Each source has its own switch, and each key has two switches:

- **Used by LanPossible**: the key may be used. A switched-off key is kept but not used.
- **Allow in key scan**: a key scan may try this key on devices it is not mapped to. It is off for a key you have not turned on yourself.

### Local System SSH

This tab lists the keys offered by the SSH agent on the computer LanPossible runs on. The agent keeps each key and signs for LanPossible, so LanPossible saves only the key's fingerprint and which key to use. It never holds the private key. The agent may ask you to approve each sign-in. LanPossible allows extra time for that.

On Linux, LanPossible connects to the agent through `SSH_AUTH_SOCK`. On Windows it uses the OpenSSH agent pipe. SSH agents built into password managers work too. The page names the agent when it can tell which one it is.

The switch **Use keys from … on …** turns the source on or off. Select **Look again** to ask the agent for its keys. If the agent is not running, the page tells you. Turn on the SSH agent in your password manager, or start the system agent (on Windows, the OpenSSH Authentication Agent service), then look again.

For each key you can see its **Type**, **Fingerprint** and the number of **Devices** that use it. **Copy key line** copies the key as a line for the host's `authorized_keys` file, starting with `restrict`. That means no terminal, forwarding or agent use, though commands still run. Use a key kept for LanPossible, not your everyday key. **Forget** removes a record of a key the agent no longer offers.

A container usually has no SSH agent. Use LanPossible's own store there.

### LanPossible

This tab is LanPossible's own store: an encrypted copy of each password or key in its database. Use it only when a host cannot use a key from the agent. A copy does not follow changes to the original.

The switch **Store passwords and keys in LanPossible on …** turns the store on. On a new install it is off until you store something. Open **Store a password or key** and fill in:

- **Label**
- **Type**: **SSH private key**, or **Password (an ASUS router)**
- **Account**: the user name. It is optional for a key (the accounts to try are used instead) and required for a password.
- **Private key** and **Passphrase, if the key is encrypted**, or **Password**
- **Allow in key scan** (keys only)
- **Where the original is (optional)**: a note of where you keep the original, such as the name of a record in your password manager

Then select **Encrypt and save**. To change a stored secret, select **Replace** and enter the whole secret again. **Remove** deletes one entry. **Remove all stored credentials** deletes every stored copy except those a device is mapped to. Keys in the agent are not touched. Deletion cannot be undone.

An administrator of a server can force either source off with `LANP_ALLOW_SSH_AGENT=false` or `LANP_ALLOW_LOCAL_SECRETS=false`. The page then says "Switched off by this server's owner." See [Installing](Installing#environment-variables).

### Accounts to try

At the bottom of **KeyRing**, **Accounts to try, separated by commas** sets the user names a key scan uses after a key's own account. The default is `root`. You can list at most eight. Keep the list short: each account is another sign-in attempt for each key, and servers may block an address after several failures.

## Trust a host's SSH key

Before LanPossible offers any key to a device, it needs the device's SSH host key fingerprint. This guards against a different machine answering at the same address.

On the device page, in **Device interrogation**:

1. Find the port a scan identified as SSH (usually 22). The **Host key** column says **Not trusted**.
2. Select **Read host key**. LanPossible connects, reads the fingerprints the host offers and stops. It sends no sign-in.
3. Check a fingerprint against the one on the host itself, then select **Trust** beside it.

To trust many at once, turn on **Trust new host keys** for a discovery network on the **Discovery** page. LanPossible then trusts every SSH device the scans have found, now and after each scan. It trusts whatever answers at that moment, so a device pretending to be another is trusted too. On a network you control that is usually fine.

## Map a key to a device

A key mapping says which key and account a device's SSH port uses. There are three ways to make one.

**Key scan (the usual way).** Once a host key is trusted, select **Find a key** on the device's row. LanPossible tries every key that is switched on and allowed in key scan, with the key's own account and then each account in **Accounts to try**. It tries at most 16 keys on a device, and the first that works is mapped. Passwords are never tried. A device has one search at a time. The **Key scans** list shows its state, how many keys were tried and any error. Select **Scan keys again** to repeat it.

**Map by hand.** Select **Map by hand** on the device's row, choose a **Key or credential**, optionally an **Account**, and select **Map**. The port must be one a scan identified as SSH, and its host key must be trusted.

**ASUS routers.** A router running ASUSWRT is read over its HTTPS web interface, not SSH, with a stored password (type **Password (an ASUS router)**). LanPossible pins the router's certificate. It reads status only and changes no router setting.

A mapped key is always tried first. If the host rejects it, a key scan tries your other keys, and a key that works replaces the mapping. **Unlink** removes a mapping. The **KeyRing** page lists which devices use each key under **Devices using these keys**.

## Interrogate

On the device row, select **Interrogate**. LanPossible queues a read. The **Interrogations** list shows its state, the time and the result: host name, operating system and architecture. Select **Cancel** to stop a queued or running read.

You can also interrogate many hosts:

- Leave **Interrogate detected devices after each scan** ticked on a discovery network. A scan then reads devices that have a mapped key, and runs a key scan on devices whose host key is trusted but that have no mapping. Known devices are read too.
- On **Discovery**, select **Interrogate SSH hosts** on a network's card. The message tells you how many reads and key scans were queued, how many are already running, and how many need a trusted host key.

Up to four devices are read at once. A device never has more than one job at a time, so that its attempts do not look like password guessing. Follow progress under **Activity > Host interrogation**.

### Results and errors

| Result | What it means |
| --- | --- |
| Host name, OS, architecture | The read worked. |
| The server key did not match the trusted fingerprint. | The host's SSH key changed or something else answered. Do not trust it until you know why. |
| The server rejected the credential. | The account does not accept that key or password. |
| The SSH agent did not sign: it is not running, no longer has the key, or the request was not approved. | Start the agent, check that it holds the key, and approve the prompt. |
| The host did not answer in time. | It is down, busy, or a firewall blocks the port. |
| The host answered with something unexpected. | The collector could not run, or its answer was not in a form LanPossible accepts. |
| The host could not be read. | Another failure. |

## What is read

| Host | How it is read | What it reports |
| --- | --- | --- |
| Linux | A short script that needs Python 3 on the host. Without Python 3, you get the name, system and architecture, and a note that coverage is partial. | Host name, system, architecture, IPv4 addresses and default route, Docker containers, libvirt virtual machines, Proxmox guests. |
| Windows | PowerShell over SSH (Windows PowerShell, or PowerShell 7 for Docker). | Host name, system, architecture, IPv4 addresses and default route, Hyper-V virtual machines, Docker containers. |
| Restricted account | An account whose SSH key runs only the installed read-only operation. | The same as the full collectors. |
| ASUS router | The router's own web interface over HTTPS. | Model, name, LAN and WAN address, netmask and gateway. |

From a successful read, LanPossible:

- Records the host's reported name, operating system and architecture, separately from the name you gave the device.
- Gives a device that is still named `Device` followed by its address the host name it reports, unless you have edited the name.
- Adds **Runs on**, **NAT through** and **Connected to** links for matching devices, with the evidence and time.
- Adds virtual machines and containers it finds that are not in the inventory, from the host's provider identity, even outside your discovery networks. A new guest at a unique address in an enabled discovery network also gets a port scan.

Docker settings such as environment variables, mounts, labels and command lines are not read. Missing tools or permissions give partial coverage, not proof that a host runs nothing. Details appear on the host's page under **Hosted by** and **Learned topology**. These are last-known reports, not live health and not proof of physical wiring.

## Encryption at rest

- Saved passwords, SSH private keys and passphrases, notification secrets, and the account saved with a key mapping are encrypted with AES-256-GCM.
- The encryption key is in `keyring.key`, a separate file next to the inventory database. On Windows it is also protected for your Windows account. On Linux the file's permissions protect it.
- Saved secrets are never sent back to the app. Only a label, type and flags are shown.

Back up `inventory.db` and `keyring.key` together. A copy of the database without its key cannot decrypt anything. If the key and database do not match, LanPossible says "the saved credential cannot be decrypted with this installation's key". Enter the credential again. A Windows desktop copy moved to another account or computer cannot be unlocked at all. Enter the credentials again there.

See [Troubleshooting](Troubleshooting#interrogation-and-the-keyring) for error messages, and [AI Agents (MCP)](AI-Agents-MCP) for what an agent can and cannot do with these features.
