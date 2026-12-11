# AI Agents (MCP)

This page explains how to let an AI agent read, and if you allow it change, your LanPossible inventory over the Model Context Protocol (MCP).

Agent access is off until you set it up in **Settings**. It can be read-only. Saved passwords, keys and tokens are never given to an agent.

## What an agent can do

An agent sees tools that run the same operations, with the same checks, as the app. For example it can search devices, read a map, list scans, start a scan of a network you already configured, read monitors, and (with full access) add or edit devices.

Every tool is one of three kinds:

| Kind | What it does | Allowed with a read-only grant |
| --- | --- | --- |
| Read | Changes nothing. | Yes |
| Write | Saves something or starts work. | No |
| Destroy | Removes something. | No |

With a read-only grant, an agent still sees every tool. A tool that would change something fails with "this agent credential is read-only".

The tools cover these areas:

| Area | Examples |
| --- | --- |
| Inventory | `list_segments`, `search_assets`, `get_asset`, `add_asset`, `rename_asset`, `add_asset_tag`, `add_asset_link`, `add_relationship`, `delete_asset` |
| Address plan | `list_addresses`, `add_address_network`, `add_address_group` |
| Discovery | `list_networks`, `save_network`, `start_network_scan`, `rescan_device`, `list_network_scans`, `get_network_scan`, `get_network_device`, `resolve_identity_review` |
| KeyRing and interrogation | `list_keyring_entries`, `list_ssh_agent_keys`, `get_ssh_host_keys`, `trust_ssh_host`, `find_device_key`, `interrogate_device`, `interrogate_network_hosts`, `list_interrogations` |
| Learned topology | `get_host_topology`, `list_learned_topology_links`, `import_host_topology`, `get_hosted_device_evidence` |
| Maps | `get_map`, `get_map_positions`, `apply_map_edit`, `list_map_groups`, `add_map_group`, `preview_segment_move`, `move_devices_to_segment` |
| Gateways | `get_network_routing`, `set_network_gateway`, `remove_network_gateway` |
| Monitoring | `list_monitors`, `save_monitor`, `service_health_status`, `host_reachability_status`, `list_activity`, `list_new_asset_alerts` |
| Notifications | `list_notification_channels`, `save_notification_channel`, `remove_notification_channel` |

Scans and reads that an agent starts return a job ID. The agent then uses the matching `get`, `list` and `cancel` tools to follow the job. List and search tools accept paging.

### What an agent cannot do

An agent has no access to the app's own settings, license, updates and agent access. That means an agent cannot:

- turn a credential source on or off, switch a key on for key scans, or change the accounts a key scan tries,
- trust every SSH host of a network at once,
- remove all stored credentials in one step,
- activate or remove a license, or change agent access.

Tools never return a password, a private key, a passphrase or a token. A tool that lists credentials returns labels, types and flags.

### Choose carefully

A read-only grant is the safe default. A full-access agent can also queue scans, interrogate hosts, trust a host key you give it, add credentials, change notification channels and delete devices. Give full access only to an agent you trust, and keep it to networks you are allowed to scan.

## Desktop app

The agent starts LanPossible itself, on the same computer, and talks to it over standard input and output. Nothing listens on the network.

1. Open **Settings**. Find **Agent access (MCP)**.
2. Choose **Read only** (on by default) or turn it off for full access.
3. Copy the configuration under it into your agent's MCP configuration.

The configuration looks like this. The `command` is the path to the LanPossible program on your computer, which Settings shows. On Linux it is `/usr/local/bin/lanpossible`.

```json
{
  "mcpServers": {
    "lanpossible": {
      "command": "<path shown in Settings>",
      "args": ["mcp", "--read-only"]
    }
  }
}
```

With **Read only** off, `args` is `["mcp"]`.

The agent uses the same inventory as the app. Scans, reads and checks the agent queues are run by the LanPossible window, so keep it open while the agent works.

## Container (web server)

An agent connects over HTTPS with a token.

1. Sign in, open **Settings**, and find **Agent access (MCP)**.
2. Choose **Read only** or turn it off for full access.
3. Select **Make a token**.
4. Copy the token now. It is shown once and is not stored. LanPossible keeps only a hash of it.
5. In your agent, add an MCP server using HTTP transport at `https://<server>:8443/mcp`, and send the token as a bearer token: `Authorization: Bearer <your-token>`. Store the token in your agent's secret storage.

Settings then shows whether access is **On** and whether the token is read-only or full-access, and when it was made.

Good to know:

- There is one token at a time. **Replace the token** makes a new one and the old one stops working at once. **Turn off** removes it.
- The **Read only** switch applies to the next token. To change what an agent can do, replace the token.
- A signed-in browser session does not open `/mcp`, and a token does not open the web pages. They are separate.
- The agent must trust the server's certificate. If your server uses its own certificate, add it to the agent's trust, or use a certificate from an authority the agent already trusts. See [Installing](Installing#using-your-own-certificate).
- Without a valid token the server answers 401 "an agent token is required".
- A request can be at most 1 MiB.

## Turning agent access off

- Desktop: remove the configuration from your agent. There is nothing to switch off in LanPossible.
- Container: select **Turn off** in **Settings**.

Never paste a token into chat or a ticket, and never send it to support. See [Troubleshooting](Troubleshooting#getting-help).
