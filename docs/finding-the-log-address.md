# 🔎 How to find the network log address

The address bar doesn't change when you open the hub's log. It stays on `/login`, because the page fetches the log separately, behind the scenes. Your browser can show you that hidden request.

You don't need to log in to the hub.

1. Open `http://192.168.0.1`.
2. Press **F12** to open the browser's developer tools, and choose the **Network** tab.
3. Click **Fetch/XHR** (or **XHR** in Firefox) to hide everything else.
4. On the hub's page, click **Check router status**, then **Network Log**.
5. Look for a new line called `eventlog`, and click it.
6. **Headers** shows the full address. **Response** shows the log.

On the hub this was written for, the address is:

```
https://192.168.0.1/rest/v1/cablemodem/eventlog
```

## What comes back

A list of events, newest first. For example:

```json
{
  "eventlog": [
    {
      "priority": "critical",
      "time": "2026-01-20T11:31:40.000Z",
      "message": "No Ranging Response received - T3 time-out;CM-MAC=00:00:00:00:00:00;..."
    }
  ]
}
```

## If yours is different

Change the `resource:` line in `packages/vm_keepalive/vm_keepalive_20_rest_sensors.yaml`, then restart Home Assistant.

The package turns off certificate checking for this one address (`verify_ssl: false`), because the hub makes its own certificate.

🔒 The response contains your equipment's MAC addresses. Hide them before sharing a screenshot.
