# Installing

This page covers installing LanPossible on Windows, Debian, Ubuntu and Fedora, running it as a container, and updating and uninstalling it.

## Choose desktop or container

| | Desktop app | Container (web server) |
| --- | --- | --- |
| Runs as | A window on your computer | A web server you open in a browser |
| Sign-in | None. Nothing listens on the network. | A user name and password you create on first run |
| Updates | The app offers them | You pull a new image |
| Agent access (MCP) | The agent starts LanPossible on the same computer | An agent connects with a token |

Both give you the same pages and the same data model. Pick the desktop app if you work from one computer. Pick the container if you want an always-on server that several people can open.

## Downloads

Get the latest release from [Releases](https://github.com/DevPossible/LanPossible/releases/latest).

| System | File |
| --- | --- |
| Windows 10 and 11, x64 | `LanPossible-Windows-x64.msi` |
| Debian 13, Ubuntu 24.04 or newer | `LanPossible-Debian-amd64.deb` |
| Fedora | `LanPossible-Fedora-x86_64.rpm` |

The release also lists `SHA256SUMS`. Compare your download with it before you install.

Windows (PowerShell):

```powershell
Get-FileHash .\LanPossible-Windows-x64.msi -Algorithm SHA256
```

Linux:

```sh
sha256sum LanPossible-Debian-amd64.deb
```

The value must match the line for that file in `SHA256SUMS`.

## Windows

1. Download `LanPossible-Windows-x64.msi`.
2. Double-click it. Windows asks for administrator approval because LanPossible installs for all users.
3. Accept the license terms and select **Install**.
4. Open **LanPossible** from the Start menu.

LanPossible installs to `C:\Program Files\LanPossible`. It draws its window with Microsoft WebView2. Windows 11 includes it. On Windows 10 the installer adds it if it is missing.

## Debian and Ubuntu

```sh
sudo apt install ./LanPossible-Debian-amd64.deb
```

Installing from the file makes `apt` fetch the libraries LanPossible needs: GTK 4 and WebKitGTK 6.0 (`libgtk-4-1` and `libwebkitgtk-6.0-4`). That is why Debian 13 and Ubuntu 24.04 are the oldest supported releases.

## Fedora

```sh
sudo dnf install ./LanPossible-Fedora-x86_64.rpm
```

`dnf` installs the `gtk4` and `webkitgtk6.0` packages it needs.

## Opening the desktop app on Linux

Open **LanPossible** from your application menu (it is in the Network category), or run `lanpossible` in a terminal. The program is installed at `/usr/local/bin/lanpossible`.

If you turn on **Minimize to the notification area** in [Settings](Settings) and your desktop shows no notification-area icons (GNOME, for example), install the AppIndicator extension.

Only one copy runs at a time. Starting LanPossible again brings the open window to the front.

## Where the desktop app keeps your data

Your inventory, saved credentials, settings and license live in one folder for your user account:

| System | Folder |
| --- | --- |
| Windows | `%AppData%\lanpossible` |
| Linux | `~/.config/lanpossible` |

| File | Holds |
| --- | --- |
| `inventory.db` | Your devices, maps, scans and monitors |
| `keyring.key` | The key that unlocks saved passwords and SSH keys |
| `settings.json` | Your settings |
| `license.json` | Your activated license |

Back up `inventory.db` and `keyring.key` together, with LanPossible closed. Neither is any use without the other. On Windows, `keyring.key` is also tied to your Windows account on that computer, so a copy does not unlock saved credentials on another account or computer. Re-enter the credentials there. See [Device Interrogation](Device-Interrogation#encryption-at-rest).

## Container

The container runs the web server. It needs Docker, or another runtime that runs Docker images, on Linux amd64 or arm64 (Docker Desktop on Windows and macOS included). The image is [devpossible/lanpossible](https://hub.docker.com/r/devpossible/lanpossible) on Docker Hub, tagged with each release's version, such as `1.1.2`, and `latest`.

### docker run

```sh
docker run -d --name lanpossible --restart unless-stopped \
  -p 127.0.0.1:8443:8443 -v lanpossible-data:/data \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/lanpossible:latest
docker logs lanpossible
```

What the options do:

- `-p 127.0.0.1:8443:8443` publishes the server on this computer only. See [Reaching the server from other computers](#reaching-the-server-from-other-computers).
- `-v lanpossible-data:/data` keeps everything in a named volume, so it survives updates.
- `--cap-drop ALL` and `--security-opt no-new-privileges` remove privileges LanPossible does not need.

### Docker Compose

Save this as `compose.yaml`:

```yaml
services:
  lanpossible:
    image: devpossible/lanpossible:latest
    container_name: lanpossible
    restart: unless-stopped
    ports:
      - "127.0.0.1:8443:8443"
    volumes:
      - lanpossible-data:/data
    cap_drop: [ALL]
    security_opt:
      - no-new-privileges:true

volumes:
  lanpossible-data:
```

Then run:

```sh
docker compose up -d
docker compose logs lanpossible
```

### First run

1. Run `docker logs lanpossible` (or `docker compose logs lanpossible`). Find the line that reads `first run: open the web page and enter setup code`, followed by a 12-character code.
2. Open <https://localhost:8443>.
3. Your browser warns about the certificate, because the server made one for itself. The log also prints `certificate SHA-256 fingerprint:` so you can check that the warning is about this server's certificate. Continue to the page.
4. Enter the setup code, a user name, and a password of at least 12 characters, then select **Create account**.

See [Getting Started](Getting-Started) for what to do next.

### Reaching the server from other computers

By default the server is reachable only from the computer running Docker. To open it from other computers on your network, change the published address, for example `-p 8443:8443` (all interfaces) or `-p <host-ip>:8443:8443` (one interface).

Before you do:

- Use your own certificate (see [Using your own certificate](#using-your-own-certificate)). The self-made certificate only names `localhost`, the loopback addresses and the container's host name, so other computers see a name mismatch.
- Use a strong password. Sign-in allows 10 tries per minute from one address, but the server is still yours to protect.
- Do not publish it to the internet.

### Using your own certificate

Mount a certificate and key into the container and tell LanPossible where they are. Set both variables, or neither.

```sh
docker run -d --name lanpossible --restart unless-stopped \
  -p 8443:8443 -v lanpossible-data:/data \
  -v /path/to/certs:/certs:ro \
  -e LANP_TLS_CERT=/certs/lanpossible.crt \
  -e LANP_TLS_KEY=/certs/lanpossible.key \
  --cap-drop ALL --security-opt no-new-privileges \
  devpossible/lanpossible:latest
```

The container runs as a non-root user (ID 65532), so the certificate and key files must be readable by that user. The certificate should name the host name you use to open the server, for example `nas.example.com`.

### Environment variables

Set these with `-e NAME=value` or an `environment:` block in your compose file.

| Variable | Default in the image | What it does |
| --- | --- | --- |
| `LANP_TLS_CERT` | not set | Path to the certificate file (PEM) inside the container. Use with `LANP_TLS_KEY`. |
| `LANP_TLS_KEY` | not set | Path to the certificate's private key file (PEM). Use with `LANP_TLS_CERT`. Giving only one of the two stops the server with an error. |
| `LANP_LISTEN` | `:8443` | The address and port the server listens on inside the container. Change the published port with `-p` instead, unless you use host networking. |
| `LANP_DATA_DIR` | `/data` | Where the server keeps its data. Leave it at `/data` unless you have a reason to move it. |
| `LANP_ALLOW_SSH_AGENT` | not set | Set to `false` to switch off keys from an SSH agent. The KeyRing page then cannot switch them on. |
| `LANP_ALLOW_LOCAL_SECRETS` | not set | Set to `false` to switch off LanPossible's own store of passwords and SSH keys. The KeyRing page then cannot switch it on. |

Without `LANP_TLS_CERT` and `LANP_TLS_KEY`, the server makes a certificate on first start, valid for two years, and keeps it in the data volume.

### What the container keeps in /data

| File | Holds |
| --- | --- |
| `inventory.db` | Your devices, maps, scans and monitors |
| `keyring.key` | The key that unlocks saved passwords and SSH keys |
| `account.json` | The sign-in account (the password is stored as a salted hash) |
| `settings.json` | Your settings |
| `license.json` | Your activated license |
| `agent.json` | The agent access token, stored as a hash (only if you turn agent access on) |
| `certificate.pem`, `certificate-key.pem` | The certificate the server made for itself (only if you did not supply your own) |

Back up the whole volume. `inventory.db` and `keyring.key` only work as a pair.

### Scanning from a container

A scan from the container reaches your network through Docker. On Docker's default network, the container usually sees routed answers but not link-level details, so MAC addresses and replies to multicast methods (SSDP, mDNS) may be missing. A scan's notes tell you when a method could not run. On Linux, host networking (`--network host`) lets the container see your network directly. If you use it, `-p` no longer applies and the image's default `LANP_LISTEN=:8443` listens on every interface of the host. Add `-e LANP_LISTEN=127.0.0.1:8443` to keep it on loopback.

Ping depends on the host: on Linux it works without extra privileges only where the system's `ping_group_range` setting allows it. See [Discovery and Scanning](Discovery-and-Scanning#detection-methods).

## Updating

### Desktop app

LanPossible checks for a newer version when it starts and every six hours. You can also open the About dialog (the **i** in a circle in the top bar), which checks right away.

When a newer version exists, an **Update to x.y.z** button appears in the top bar.

1. Select **Update to x.y.z**. The **Update LanPossible** dialog shows the new version and yours.
2. Select **Install and restart**. LanPossible downloads the installer, checks it, closes, installs, and opens again. Select **Later** to wait.
3. Approve the administrator (Windows) or password (Linux) prompt that appears.

If this copy cannot install the update itself, for example because it did not come from the MSI, `.deb` or `.rpm`, the dialog shows **Open downloads** instead. Download the new file from [Releases](https://github.com/DevPossible/LanPossible/releases/latest) and install it the same way you installed the first one. Your data stays in place.

A license covers every update within its major version. See [Free and Licensed](Free-and-Licensed).

### Container

Pull the new image and replace the container. Your data stays in the volume.

```sh
docker pull devpossible/lanpossible:latest
docker rm -f lanpossible
```

Then run the same `docker run` command as before. With Compose, run `docker compose pull` and `docker compose up -d`.

```sh
docker pull devpossible/lanpossible:latest
docker stop lanpossible
docker rm lanpossible
# then run the same docker run command again
```

With Compose:

```sh
docker compose pull
docker compose up -d
```

Sessions are kept in memory, so everyone signs in again after an update or restart.

## Uninstalling

Before you uninstall, you can free this computer's license activation: open [Settings](Settings), and under **License** select **Remove license from this computer**. See [Free and Licensed](Free-and-Licensed).

| System | How |
| --- | --- |
| Windows | Open **Settings > Apps > Installed apps**, find **LanPossible**, and uninstall it. |
| Debian, Ubuntu | `sudo apt remove lanpossible` |
| Fedora | `sudo dnf remove lanpossible` |
| Container | `docker stop lanpossible` then `docker rm lanpossible` |

Uninstalling leaves your data. To delete it too, remove the data folder listed under [Where the desktop app keeps your data](#where-the-desktop-app-keeps-your-data), or for the container run `docker volume rm lanpossible-data`. Deleting the data cannot be undone.
