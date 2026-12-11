# Free and Licensed

This page explains what the free edition includes, what a personal license adds, and how to buy, activate, move and remove a license.

## The free edition

The free edition holds 30 top-level devices. A top-level device is one you keep in your inventory, whether discovery found it or you added it by hand. Virtual machines and containers under a device do not count. A device counts as one of those when it has a **Runs on** relationship to a host. See [Inventory](Inventory#relationships).

Everything else works the same in both editions.

### What happens at the limit

- A scan stops saving new devices. The scan page shows how many were over the limit, and marks those rows **Not added · free edition is full**. It says: "The free edition holds 30 devices. Add a license and scan again to save the rest." The devices you already have are not touched.
- Adding a device by hand fails with a message that the free edition holds up to 30 devices, and tells you to delete one or enter a license key.

You can make room by deleting devices. See [Inventory](Inventory#delete-a-device).

On the free edition, the top bar has an **Upgrade** button. It opens a dialog with **Not now**, **I have a key** (which takes you to **Settings**) and **Buy a license**.

## The personal license

A personal license removes the limit. It is one purchase with no expiry. It includes every update to the major version you bought, which is 1.x today. It is for one person, for home or work use, on up to five computers. It is not an organization license. If your organization needs one, email support@devpossible.com.

When a new major version comes out, a license for the earlier one keeps working with the versions it covers. A version it does not cover shows a message about buying the upgrade.

### Buy

**[Buy a personal license](https://buy.polar.sh/polar_cl_iQOhbYRrTi40VS42hKdaKVgCTwXLGgcoVHoOh4GybFy)**. The purchase gives you a license key. Find your key and manage activations in the [customer portal](https://polar.sh/devpossible/portal).

You can also select **Buy a license** in **Settings** or in the **Upgrade** dialog.

## Activate a key

1. Open **Settings**, and find **License**.
2. Paste your key into the **License key** field.
3. Select **Activate**.

LanPossible contacts the license service to claim one of your key's activations for this computer. The computer needs internet access for this step. When it works, **License** reads "Licensed" with your plan and a shortened form of your key, and the limit is gone. The **Upgrade** button disappears.

Your key stays on this computer. Never send your license key to support or post it anywhere.

### The container

Activate in **Settings** in the web page, the same way. The license is saved in the data volume as `license.json`, so keep the volume when you update or replace the container. A new, empty volume would need another activation.

### Staying licensed

- LanPossible confirms your license with the license service about once a day when it can.
- If it cannot reach the service, a license that was confirmed keeps working for 30 days. After that, **License** shows "LanPossible hasn't been able to confirm this license for 30 days. Connect to the internet once." Connect once and it recovers.
- A computer that is not online for long, for example on an isolated lab network, only needs internet access once in a while.

## Move a license to another computer

A key allows up to five computers. To free one activation, open **Settings**, and under **License** select **Remove license from this computer**. LanPossible releases the activation, and this computer goes back to the free edition. Then activate the key on the other computer.

If you cannot reach the first computer, for example because it is gone, release its activation in the [customer portal](https://polar.sh/devpossible/portal).

## Messages you may see

| Message | What to do |
| --- | --- |
| That license key wasn't recognized | Check you pasted the whole key, without extra characters. |
| That key can't be activated: it has no activations left, or it is no longer active. Release one in the customer portal | Release an activation you no longer use in the customer portal, or remove the license from a computer you no longer use. |
| Couldn't reach the license server | Check the computer's internet access and try again. |
| That key is for a different product | The key belongs to a product other than LanPossible. |
| This license is no longer active on this computer. Check it in the customer portal, then activate again. | The activation was released, or the license was refunded or disabled. Check the portal, then activate again. |
| This license covers LanPossible 1.x. This is version … | Your license does not cover this major version. The message says what to buy. |
| LanPossible hasn't been able to confirm this license for 30 days. Connect to the internet once. | Connect the computer to the internet. |
| Couldn't release the activation, so the license is unchanged | **Remove license from this computer** needs the license service. Try again when you are online. |

For anything else, see [Troubleshooting](Troubleshooting#getting-help).
