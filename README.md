# 🛩️ Hub 5 Black Box

**A long memory for your Virgin Media Hub 5.**

The Hub 5 maintains a network connection log but retains only the recent events. This Home Assistant project copies every event into a permanent file, and shows you which days were good and which weren't.

![Grid of the last 14 days, with green, amber, red and grey squares](images/history-bad-day.png)

*Example using real events from September 2025, with the dates changed.*

> ### 🤝 A friendly note
> This isn't a complaint about Virgin Media or its staff. The hub only keeps its recent events, so by the time you speak to support, the useful ones may have rolled off. A longer record helps **both sides** find a fault faster.
>
> An event in the log doesn't always mean something is wrong. Many are routine, and some come from loose cables or equipment in the home.
>
> This is an independent hobby project and is not affiliated with or endorsed by Virgin Media. The Virgin Media name is used solely to identify the Hub 5 hardware.

## ✨ What you get

- 📜 **A permanent log.** Each event is written once, in order, to a plain text file.
- 📊 **A 14-day grid** showing which days had problems, and what kind.
- 📅 **Today's counts** for T3, T4, Loss of Sync and more, each explained in plain English.
- 🩺 **A health check** that tells you whether the log is being kept.
- 🔔 **A message in Home Assistant** if logging stops for about 30 minutes.

Your log stays in your home, and **your hub password isn't needed**.

![The Logging Health tab, with four green ticks](images/logging-health.png)

## 🧰 What you need

- A Virgin Media **Hub 5** in router mode, at `192.168.0.1`
- **Home Assistant OS or Container.** It's been run on versions 2026.10 and 2026.12.
- [HACS](https://hacs.xyz), with two cards installed: **button-card** and **card-mod**
- A way to edit files in `/config`, such as the File editor or Samba add-on

To check your hub, open this address in a browser at home:

```
https://192.168.0.1/rest/v1/cablemodem/eventlog
```

You should see a page of text starting with `eventlog`. Your browser may warn you about the certificate, because the hub makes its own.

## 🚀 Setting it up

First, take a full backup of Home Assistant.

### 1. Allow the log folder

Create a folder called `z_file_notifications` inside `/config`. Then add this to `configuration.yaml`:

```yaml
homeassistant:
  allowlist_external_dirs:
    - /config/z_file_notifications
  packages: !include_dir_named packages
```

If you already have a `homeassistant:` section, add the lines to that one. Don't make a second.

**Restart Home Assistant.** Without this step, it will refuse to write the log.

### 2. Create the log writer

1. Go to **Settings → Devices & services → Add integration → File**.
2. Choose the **notification** option.
3. Enter this path, and leave **timestamp** off:
   ```
   /config/z_file_notifications/vm_keepalive_log_tracking.txt
   ```
4. Open the new entity's settings and change its entity ID to exactly:
   ```
   notify.hub5_event_log
   ```

### 3. Add two pings

Add the **Ping (ICMP)** integration twice, once for each address:

| Address | What it is | Entity it should create |
|:--|:--|:--|
| `192.168.0.1` | Your hub | `binary_sensor.192_168_0_1` |
| `8.8.8.8` | Google, to test the internet | `binary_sensor.8_8_8_8` |

If the entity IDs are different, rename them to match.

### 4. Add the package

Copy the `packages/vm_keepalive` folder into `/config/packages/`, so you have:

```
/config/packages/vm_keepalive/vm_keepalive_00_readme.yaml
/config/packages/vm_keepalive/vm_keepalive_10_helpers.yaml
...
```

Go to **Developer tools → YAML → Check configuration**. If it's happy, restart.

### 5. Add the dashboard

1. Go to **Settings → Dashboards → Add dashboard → New dashboard from scratch**.
2. Open it, then click the **pencil → three dots → Raw configuration editor**.
3. Replace everything with the contents of `dashboard/hub5_black_box_dashboard.yaml`, and save.

### 6. Check it's working

Open the **Logging Health** tab. After a few minutes you should see four green ticks, and the log will hold everything your hub currently remembers.

## 🚦 What the events mean

| Event | In plain English |
|:--|:--|
| 🔴 **T4 timeout** | The hub lost contact with the network |
| 🔴 **Loss of Sync** | The hub lost the network's signal |
| 🔴 **SYNC failure** | The hub can't lock onto the signal |
| 🟠 **T3 timeout** | The hub called and got no reply. A few are normal |
| 🟠 **T1, T2 timeout** | The hub is having trouble starting to talk |
| 🟠 **MDD timeout** | The list of channels didn't arrive |
| 🟠 **Power warning** | About how strongly the hub transmits |
| 🟢 **Reconnected** | Back online, so look at what happened just before |
| 🟢 **DHCP warning** | Usually routine |

The colours on the grid are this project's own rule of thumb, not an official limit. You can change them near the top of the grid's code in the dashboard.

There's a made-up [sample log](examples/sample_log.txt) if you'd like to see what one looks like.

## ☎️ Before you contact support

1. Check the cable is finger-tight at the hub and the wall.
2. Restart the hub once.
3. Note the dates and times from the **History** tab, and offer to share the log.

Exact times are far more useful than "it keeps dropping".

🔒 **Before posting a log in public,** remove the `CM-MAC` and `CMTS-MAC` numbers. They identify your equipment.

## 🆘 If something isn't right

| What you see | What to try |
|:--|:--|
| "Access to the file is not allowed" | Do step 1, and restart |
| Logging Health says the file writer is missing | Check the entity ID in step 2 is exactly `notify.hub5_event_log` |
| The hub isn't answering | Try the hub address above in a browser |
| Hub 5 Online is unavailable | Check the ping entity IDs in step 3 |
| Grey squares on the grid | The hub doesn't remember those days. Your log file might |
| Nothing new for days | Good news. A healthy line is quiet |

## 📝 Good to know

- **It's been tested on one Hub 5**, at one house. Other hubs and firmware may behave differently.
- The hub's address isn't officially documented, so a firmware update could change it. [Here's how to find it](docs/finding-the-log-address.md).
- **Modem mode hasn't been tested.** The hub normally uses `192.168.100.1` in that mode, so you'd need to change the address and the ping sensor's name in the package files.
- The grid shows what the **hub** remembers. The text file is your permanent record.
- The entities start with `vm_keepalive_`, which was the project's first name.

## 🔗 Similar projects

- [DOCSight](https://github.com/itsDNNS/docsight) is a much larger monitor for many cable modems, including the Hub 5. It needs its own container, and also covers signal levels.
- [Cable Modem Monitor](https://github.com/kwschulz/cable_modem_monitor) is a Home Assistant integration for cable modem signal quality.

This one is for people who just want the hub's own log, kept safely, using files they can read and change.

## 📄 Licence

[MIT](LICENSE). You're free to use, change and share it. It comes with no guarantee.
