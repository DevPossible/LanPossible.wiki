# Monitoring and Notifications

This page covers monitors (repeated checks of a device), the Activity page, and the channels that tell you when something changes: webhook, email, Telegram and Pushbullet.

## Two kinds of check

Add monitors on a device's page, under **Monitoring**. Each monitor checks one endpoint.

| Check | What it does | Target you enter |
| --- | --- | --- |
| **Reachability (TCP)** | Opens one TCP connection and sends nothing. A refusal still counts as a response, because something answered. | An IP address and port, such as `192.168.1.10:22` |
| **HTTPS service health** | Makes one request with no credentials. The certificate must be valid. Redirects are not followed. A 2xx answer is healthy and a 5xx answer is unhealthy. | An `https://` URL, such as `https://nas.example.com/` |

A check waits up to 3 seconds. A check describes one endpoint as seen from LanPossible. It is not proof that a device is powered on.

### Add a monitor

1. Open the device in **Inventory**.
2. Under **Monitoring**, open **Add a monitor**.
3. Choose **Check**, enter the **IP address and port** or the **HTTPS URL**, and set **Seconds between checks** (5 to 86400, default 60).
4. Leave **Enable this monitor** ticked, and select **Save monitor**.

The URL cannot contain a user name, query or fragment, so that no secret travels in the address. The reachability target must be a unicast IP address and a port.

Select **Edit** beside a monitor to change its interval or pause it. Changing the target makes a new monitor with a new history. Select **Remove** to delete a monitor and its history. The device stays.

### How a state is decided

Two checks in a row must agree before the state changes. This stops one lost packet from raising an alarm.

| Badge | Meaning |
| --- | --- |
| **Unknown** | No confirmed result yet. |
| **Responding** | A reachability monitor confirmed a response. |
| **Not reachable from LanPossible** | A reachability monitor confirmed no response. |
| **Healthy** | An HTTPS monitor confirmed 2xx answers. |
| **Unhealthy** | An HTTPS monitor confirmed 5xx answers. |

Each monitor also shows what its last check saw:

| Last check | Meaning |
| --- | --- |
| TCP connection established | The port accepted a connection. |
| Connection refused; something answered | The port refused, which still shows the host is up. |
| No response or route from LanPossible | Nothing came back. |
| Inconclusive; the last confirmed state stays | The check could not tell. |
| Successful response | A 2xx answer. |
| Service error response | A 5xx answer. |
| Check failed; the last confirmed state stays | A certificate problem, a timeout, or another answer such as 404. The state does not change. |

Up to 16 checks run at once. A paused monitor shows **Paused**.

## The Activity page

Open **Activity** in the **Operate** group. It has three tabs:

| Tab | What it shows |
| --- | --- |
| **Scans** | Every scan, newest first, with progress. See [Discovery and Scanning](Discovery-and-Scanning). |
| **Host interrogation** | Interrogations and key scans, queued, running and finished, with **Cancel**. See [Device Interrogation](Device-Interrogation). |
| **Devices and health** | Every monitor with its state, and **Recent activity**. |

**Recent activity** lists these events, with each channel's delivery status:

| Event | When it happens |
| --- | --- |
| **New device** | A scan saved a device it had not seen. |
| **Service unhealthy** | An HTTPS monitor became unhealthy. |
| **Service recovered** | An HTTPS monitor became healthy again. |
| **Reachability lost** | A reachability monitor lost its response. |
| **Reachability recovered** | A reachability monitor responds again. |

Only a change into a down state and the recovery from it make an event. A first confirmation of "up" does not.

## Notifications

Open **Settings**, then **Notifications**. All channels are off until you set them up. You can have one of each kind.

What each channel sends:

| Channel | Sends |
| --- | --- |
| **Webhook** | **New device**, **Service unhealthy** and **Service recovered**. |
| **Email** | **Service unhealthy** and **Service recovered**. |
| **Telegram** | **Service unhealthy** and **Service recovered**. |
| **Pushbullet** | **Service unhealthy** and **Service recovered**. |

Reachability changes are recorded on the Activity page but are not sent anywhere.

Messages are short on purpose. A message names no device, address or URL. Email, Telegram and Pushbullet say "LanPossible: Service unhealthy" or "LanPossible: Service recovered", with the time. Open **Activity** to see which device it was.

Only events from after a channel is on are sent. Turning a channel on later does not send older events.

### Set up a channel

Open the channel's section, fill in the fields, and select its save button, such as **Save Webhook**. Use the switch beside the channel's name to pause or resume it. Pausing keeps its settings and secret. The remove button, such as **Remove Webhook**, deletes the channel and its secret. Secrets are encrypted, and are never shown again: the field says "Saved; leave empty to keep it".

| Channel | Fields | Notes |
| --- | --- | --- |
| **Webhook** | **HTTPS URL**, **Bearer token (optional)** | An `https://` address with no user name, query or fragment. LanPossible posts JSON with an event ID, type and time. If you set a token, it is sent as `Authorization: Bearer <your-token>`. |
| **Email** | **Mail server**, **Port** (default 587), **Sender address**, **Recipient address**, **User name (optional)**, **Password** | The server must offer STARTTLS with a valid certificate. LanPossible sends nothing, not even the password, unless the connection upgrades to verified TLS. Sender and recipient must be plain addresses. |
| **Telegram** | **Chat ID**, **Bot token** | Your own bot sends to one chat. The chat ID is a number. |
| **Pushbullet** | **Device ID**, **Access token** | Sends to one device. |

A webhook posts a body like this:

```json
{"eventId":"<event-id>","eventType":"service_unhealthy","occurredAt":"2026-01-01T12:00:00Z"}
```

`eventType` is one of `new_asset`, `service_unhealthy` and `service_recovered`. The `eventId` is the same on every attempt, so a receiver can ignore repeats.

If you change a channel's destination, such as the webhook URL or the mail server, enter its secret again. A saved secret is only kept while it goes to the same place.

### Delivery

LanPossible makes up to three attempts per message, usually waiting 5 to 15 seconds between attempts. It retries only failures that may fix themselves, such as a timeout or a busy server. It does not retry when a resend might deliver twice, or when it would never work, such as a certificate problem. A message waiting for a channel that is paused or changed shows **Paused**.

Delivery status on the Activity page:

| Status | Meaning |
| --- | --- |
| **Pending** | Waiting to be sent or retried. |
| **Delivered** | A webhook receiver accepted it. |
| **Accepted** | Email, Telegram or Pushbullet accepted it. That is not proof it arrived. |
| **Failed** | It could not be sent. |
| **Paused** | The channel is paused or its destination changed. |

LanPossible does not log or keep provider errors, because some contain the token.

LanPossible has to be running to check and to send. For a desktop app, that means it is open (it can sit in the notification area, see [Settings](Settings#window)).
