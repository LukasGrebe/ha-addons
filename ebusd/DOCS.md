# Home Assistant App: eBUSd

> **This app is a transparent wrapper.** It packages the unmodified
> [ebusd](https://ebusd.eu) binary from [john30/ebusd](https://github.com/john30/ebusd)
> into a Home Assistant supervised container. Nothing more.

**If something isn't working, the answer is almost always in the ebusd docs, not here.**
Issues with device communication, CSV message definitions, MQTT entity values, bus
errors, or heating-system behaviour belong with the ebusd project:

- [ebusd wiki](https://github.com/john30/ebusd/wiki) — primary reference
- [ebusd wiki: Run](https://github.com/john30/ebusd/wiki/2.-Run) — all command-line flags
- [ebusd-configuration](https://github.com/john30/ebusd-configuration) — message CSV files
- [ebusd discussions](https://github.com/john30/ebusd/discussions) — community support

Open an issue in [this repository](https://github.com/LukasGrebe/ha-addons/issues) only
for problems specific to running ebusd inside Home Assistant Supervisor (startup failures,
HA integration, config folder access).

---

## Setup

### 1. Connect your hardware

Connect a compatible [eBUS hardware interface](https://github.com/john30/ebusd/wiki/6.-Hardware)
to your Home Assistant device — either USB or network-attached.

### 2. Install and configure Mosquitto

This app communicates with HA via MQTT. Install the **Mosquitto broker** app from the
HA App Store and start it. The ebusd app will auto-detect it.

### 3. Configure the adapter

In the app configuration, set one of:

- **USB eBUS adapter** — select the TTY device from the picker (e.g. `/dev/serial/by-id/...`)
- **Network / enhanced-protocol adapter** — enter the full device string including
  protocol prefix, default port 9999 may be omited e.g. `ens:192.168.1.100` or `enh:192.168.1.100:123`

Leave both blank to let ebusd attempt mDNS auto-discovery.

### 4. Configure ebusd options

Use the **Additional ebusd options** list to pass flags to ebusd. Add one flag per entry.
Each flag must be its own entry — do not combine multiple flags in one line.

The following are always set by the addon and do not need to be added manually:

| Flag | Source |
|---|---|
| `--foreground` | always |
| `--updatecheck=off` | always |
| `--mqtthost/port/user/pass` | auto-filled from Mosquitto broker (see [MQTT](#mqtt)) |
| `--mqttjson` | auto-added when **Seed HA MQTT integration config** is enabled |
| `--mqttint=/config/mqtt-hassio.cfg` | auto-added when **Seed HA MQTT integration config** is enabled |

Common flags to add:

| Flag | Purpose |
|---|---|
| `-s` or `--scanconfig` | Scan the bus for known devices on startup |
| `--pollinterval=30` | Increase default 5 second Poll interval to 30 seconds |
| `--httpport=8889` | Enable HTTP port for the ebusd web interface |
| `--log=bus:debug` | Enable debug logging for the bus |
| `--configlang=de` | Prefer German message definitions |
| `--configpath=/config/` | Use local message definition files (see [Custom message definitions](#custom-message-definitions)) |
| `--mqtttopic=myheating` | Override the default `ebusd` MQTT topic prefix |

Full flag reference: [ebusd wiki: Run](https://github.com/john30/ebusd/wiki/2.-Run)

### 5. Start the app

Start the app and watch the log. A successful startup looks like:

```
[INFO] eBUSd addon version 26.1.x
[INFO] ebusd --foreground --updatecheck=off --mqtthost=... --mqttjson ...
```

Entities appear in HA in [the MQTT Domain](https://my.home-assistant.io/redirect/integration/?domain=mqtt) after the first successful bus scan.

---

## MQTT

### Auto-configured credentials (Mosquitto broker)

When the [HA App: Mosquitto broker](https://github.com/home-assistant/addons/tree/master/mosquitto) is running, the ebusd addon automatically reads its
host, port, username and password from the Supervisor and passes them to ebusd as
`--mqtthost`, `--mqttport`, `--mqttuser`, `--mqttpass`. No manual configuration is needed.

If the broker is not available yet (e.g. at boot), the addon checks again up to 3 times, 10 seconds
apart, before it starts ebusd. If there is still no broker after 30 seconds, ebusd starts without
MQTT. Once the broker is running, restart the addon to enable MQTT.

### Using an external MQTT broker or disabeling auto configuration

To connect to a broker other than the HA Mosquitto addon, add `--mqtthost=` to
`commandline_options`. The addon detects this and skips the Supervisor auto-fill:

```
--mqtthost=192.168.1.10
--mqttport=1883
--mqttuser=myuser
--mqttpass=mypass
```

### HA MQTT discovery (`seed_mqtt_cfg`)

The **Seed HA MQTT integration config** option (default: enabled) controls whether the
addon manages the `mqtt-hassio.cfg` integration config file for you:

- **On first start** — copies the bundled `mqtt-hassio.cfg` to
  `/addon_configs/<slug>/mqtt-hassio.cfg` (i.e. `/config/mqtt-hassio.cfg` inside the container)
  and automatically adds `--mqttint=/config/mqtt-hassio.cfg` and `--mqttjson` to the
  ebusd arguments. This enables HA MQTT auto-discovery for all devices ebusd finds.
- **On subsequent starts** — the file is not overwritten; the log will remind you that
  seeding is still active and tell you how to take full ownership.

**To disable** — set **Seed HA MQTT integration config** to `false`. The addon will no
longer add `--mqttint` or `--mqttjson` automatically. Add them to `commandline_options`
yourself if still needed.
Seeding is
skipped automatically when a custom `--mqttint` is detected;

**To use a custom integration config** — place it in `/addon_configs/<slug>/your-file.cfg` and add `--mqttint=/config/your-file.cfg` to `commandline_options`. (Also add `--mqttjson` manually if your config requires it).

> **Note:** `--mqttjson` and `--mqttint` are independent flags. The seeded
> `mqtt-hassio.cfg` is built for JSON payloads, but a custom integration config may or
> may not require `--mqttjson` — only you know which.

---

## Migrating ebusd options from version 25.1 or older

The configuration schema changed significantly in version 26.1. Individual config fields
(`scanconfig`, `loglevel_all`, `mqtttopic`, `mode`, `readonly`, etc.) have been removed.

**At startup the app will warn you if it detects your old config fields** — look for lines
starting with `DEPRECATED CONFIG FIELDS DETECTED` in the log.

To migrate, translate your old fields into `commandline_options` list entries:

| Old field | New entry in commandline_options |
|---|---|
| `scanconfig: true` | `-s` or `--scanconfig` |
| `loglevel_all: info` | `--log=all:info` |
| `loglevel_bus: debug` | `--log=bus:debug` |
| `mqtttopic: foobar` | `--mqtttopic=foobar` |
| `mqttint: /etc/ebusd/custom_mqtt.cfg` | `--mqttint=/config/custom_mqtt.cfg` (see below) |
| `readonly: true` | `--readonly` |
| `pollinterval: 30` | `--pollinterval=30` |
| `http: true` | `--httpport=8889` |
| `configpath: /config/ebusd/` | `--configpath=/config/` (see below) |
| `mode: ens` + `network_device: 192.168.1.1:9999` | set **network\_device** to `ens:192.168.1.1` (default port 9999 can be omited) |
| `mqttvar: filter-direction=r` | `--mqttvar=filter-direction=r` |

MQTT credentials (`mqtthost`, `mqttport`, `mqttuser`, `mqttpass`) are now 
auto-configured from the HA Mosquitto broker — remove them from your config entirely. Auto-configuration is disabled if `--mqtthost` is set

---

## App config folder

The app config folder is at `/addon_configs/2ad9b828_ebusd/` on the HA host and mounted at
`/config` inside the running container. It is included in HA backups.

The prefix `2ad9b828` is derived from the repository URL as you added it
(`https://github.com/LukasGrebe/ha-addons/`); a different spelling of the URL, or a
[test version](#testing-upcoming-versions), gets a different prefix. If the folder
does not exist, look into `/addon_configs/` for the `…_ebusd` folder.

Access it via:

- **Studio Code Server** (VS Code in browser addon) — full filesystem access, browse to `/addon_configs/2ad9b828_ebusd/`
- **SSH** (Advanced SSH addon) — `cd /addon_configs/2ad9b828_ebusd/`
- **Samba** — exposed as the `addon_configs` share


| Host path | Container path | Purpose |
|---|---|---|
| `/addon_configs/2ad9b828_ebusd/mqtt-hassio.cfg` | `/config/mqtt-hassio.cfg` | MQTT integration config (seeded on first start when **Seed HA MQTT integration config** is enabled) |
| `/addon_configs/2ad9b828_ebusd/` | `/config/` | Local message definition CSV files |

## Migrating config folder from version 25.1 or older

The config folder moved from `/config/` (shared with HA) to a dedicated app config
folder. Any files you had in `/config/` (e.g. custom `mqtt-hassio.cfg` or local CSV
files) need to be copied to the new location.

| Old path (≤25.1) | New path (≥26.1) |
|---|---|
| `/config/mqtt-hassio.cfg` | `/addon_configs/2ad9b828_ebusd/mqtt-hassio.cfg` |
| `/config/ebusd-configuration/` | `/addon_configs/2ad9b828_ebusd/` |

Copy your files via SSH or Studio Code Server. The `mqtt-hassio.cfg` is seeded
automatically on first start if it doesn't exist yet — you only need to copy it if you
have a customised version.

After migrating, restart the app and confirm the warning is gone from the logs.


---

## Using ebusctl (interactive shell)

`ebusctl` is the command-line client for querying the bus directly.

### Via the built-in terminal (easiest)

Click **Open Web UI** on the addon's Info page. This opens a full shell inside the
running container — no extra addons needed.

```bash
ebusctl info
ebusctl scan result
ebusctl read -f OutsideTemp
ebusctl find -d -r
log Modus geändert   # note what you did, see "Logging what you did" below
```

### Via SSH (alternative)

Requires the [Advanced SSH & Web Terminal](https://github.com/hassio-addons/addon-ssh)
addon with **Protection mode** disabled on the ebusd addon's Info page.

```bash
docker exec -it $(docker ps --filter name=ebusd --format '{{.ID}}') /bin/bash
```

### Via raw TCP

Port 8888 accepts raw TCP — useful for quick queries or scripting. You must first expose
the port under **Network** on the addon's Configuration page (set host port for 8888/tcp).

```
telnet <HA-IP> 8888
```

See [ebusd wiki: TCP client commands](https://github.com/john30/ebusd/wiki/3.1.-TCP-client-commands).

---

## Custom message definitions

ebusd fetches message definitions automatically from [ebus.github.io](https://ebus.github.io)
when `--scanconfig` is set. **You don't need to configure anything for this to work.**

To use local definition files instead, clone the
[ebus.github.io](https://github.com/eBUS/ebus.github.io) repo into the app config folder
and add to `commandline_options`:

```
--configpath=/config/ebusd-configuration/en
```

ebusd expects to find `.csv` files directly in the configpath root (loaded on every
startup) and/or `<manufacturer>/*.csv` subdirectories (loaded per-device when
`--scanconfig` is active). A CDN clone adds a language layer on top (`en/`, `de/`, etc.)
— point `--configpath` at the language subdirectory, not the repo root.

> **Tip:** The addon checks your `--configpath` at startup and warns if no CSV files are
> found at the expected locations. If it detects CSV files in a nearby directory (parent
> or language subdir), it will suggest the correct path — watch the log for
> `Did you mean...` messages.
>
> HTTP/HTTPS configpath URLs are skipped by this check.

> **Note:** `/config/` inside the container maps to
> `/addon_configs/2ad9b828_ebusd/` on the HA host — not to the HA `/config/` folder.
> A common mistake is setting `--configpath=/config/ebusd` when the CSV files are
> actually in `/config/` (i.e. the addon config root).

For authoring custom definitions, see the
[ebusd-configuration](https://github.com/john30/ebusd-configuration) repo and the
[ebus-notebook](https://github.com/john30/ebus-notebook) VS Code extension.
The toolchain uses TypeSpec (`.tsp` files) compiled to CSV — this requires a local
Node.js install and is not possible inside the HA VS Code addon.

---

## SQLite telegram log

Set **SQLite telegram log (database file)** to store every telegram ebusd receives from
the bus in an SQLite database: also telegrams without a message definition, ebusd's own
telegrams, and broken ones (CRC errors, NAK, no answer).

```yaml
sqlite_db: /share/ebusd/telegrams.db
sqlite_retention_days: 10
```

- `/share/…` can also be read by Home Assistant itself (e.g. the
  [SQL integration](https://www.home-assistant.io/integrations/sql/)) and other apps.
  `/config/…` is the app config folder (`/addon_configs/2ad9b828_ebusd/` on the host).
- Telegrams older than **SQLite telegram log retention** days are deleted every hour
  (default 10, `0` keeps everything). A telegram takes about 75 bytes. A heating system
  with about 120,000 telegrams per day (heater, controller and ebusd reading values, the
  bus about 12 % busy) needs about 9 MB per day or 3.3 GB per year; a bus that is busy all
  the time needs at most about 75 MB per day. Both folders are part of HA backups.
- The app enables ebusd's binary dump of received bytes (`--dump`, `--dumpfile`,
  `--dumpflush`, `--dumpsize`) and points it at a FIFO read by the logger. Don't add dump
  options to `commandline_options` (the telegram log is then disabled), and don't run
  `ebusctl dump`: it switches the dump off until you run it again.
- Don't open the database over the Samba share while the app is running (SQLite locking
  does not work over network shares). Copy the file or use the built-in terminal.
- Versions 26.1.9 and 26.1.10 of the app cannot use a database written by a newer version:
  their telegram log stays off (`unable to open database … has schema version 2`), ebusd
  runs normally. To go back to one of them, give it another `sqlite_db` file.

### Table `telegram`

One row per telegram, i.e. per sequence of bytes between two SYN (`aa`). The columns follow
the eBUS telegram structure `QQ ZZ PB SB NN DD… CRC ACK NN DD… CRC ACK SYN`:

| Column | Content |
|---|---|
| `ts` | arrival time of the first byte, integer nanoseconds since 1970-01-01 UTC; unique, the key of the table |
| `qq` | source address (master) |
| `zz` | destination address |
| `pb`, `sb` | primary and secondary command |
| `nn` | number of data bytes of the master part |
| `dd` | data bytes of the master part |
| `crc` | CRC of the master part |
| `ack` | `00` (ACK) or `ff` (NAK) from the destination; empty for broadcasts |
| `s_nn`, `s_dd`, `s_crc` | number of data bytes, data bytes and CRC of the slave answer (`MS` only) |
| `s_ack` | `00` (ACK) or `ff` (NAK) from the source for the slave answer |
| `status` | `ok`; `crc` CRC mismatch; `nak` rejected again after the repetition; `timeout` ended by SYN before complete (e.g. slave did not answer); `invalid` invalid address or ACK byte; `escape` invalid escape sequence; `trailing` extra bytes after a complete telegram |
| `raw` | all bytes between the two SYN exactly as received (escaped), only if they are not just the columns `qq` to `s_ack` one after the other: for telegrams with escape sequences, repetitions after NAK and broken ones |

Single bytes are stored as integers, data bytes unescaped as binary (BLOB: `hex(dd)` shows
them, `dd = x'0d2800'` compares them). Columns of parts that were not received are empty
(`NULL`). If a part is repeated after a NAK, the columns hold the repetition and `raw` holds
both. Telegrams that ebusd hands over at once share their arrival time; they get
consecutive nanoseconds, so that `ts` stays unique.

The table is ordered by `ts`, so time ranges are fast, and has one index `(pb, sb, zz, qq)`
for telegrams of a command, optionally of one destination and source. A query that
filters neither by time nor by command (e.g. only by `qq`) reads the whole table; add a
time range to keep it fast.

The view `telegram_hex` shows the same rows with readable UTC and local times, bytes in
hex, the `type` (`BC` broadcast, `MM` master-master, `MS` master-slave), the master and
slave part in ebusd's `QQZZPBSBNNDD` / `NNDD` notation (as in `ebusctl grab` and ebusd's
`received unknown MS cmd` log lines) and `raw` for all telegrams.

**Timestamps** are taken by the logger with a nanosecond clock when ebusd hands over each
byte, typically a few hundred microseconds after ebusd read it from the adapter.

**Enhanced adapters** (`enh:`, `ens:`) report the source address of ebusd's own telegrams
to ebusd as sent instead of received, so it is missing from ebusd's dump. The logger
restores it from ebusd's own address (`--address`, default `31`) when that gives a valid CRC.

### Querying

In the built-in terminal (**Open Web UI**):

```bash
sqlite3 -box /share/ebusd/telegrams.db \
  "SELECT time_local, master, slave, status FROM telegram_hex ORDER BY ts DESC LIMIT 20"
```

Query the table with hex literals to use the index:

```sql
-- latest answers of the heater (08) to ebusd (31) reading register 0d 28 00 (B5 09)
SELECT ts, hex(s_dd) FROM telegram
WHERE qq = 0x31 AND zz = 0x08 AND pb = 0xb5 AND sb = 0x09 AND dd = x'0d2800'
ORDER BY ts DESC LIMIT 20;

-- telegrams per command during the last hour
SELECT printf('%02x%02x', pb, sb) AS cmd, count(*) AS n FROM telegram
WHERE ts > (strftime('%s', 'now') - 3600) * 1000000000
GROUP BY pb, sb ORDER BY n DESC;

-- bus errors per day
SELECT date(ts / 1000000000, 'unixepoch') AS day, status, count(*) FROM telegram
WHERE status != 'ok' GROUP BY day, status;
```

For a Home Assistant sensor, add the **SQL** integration with the database URL
`sqlite:////share/ebusd/telegrams.db` and e.g. the query
`SELECT count(*) AS errors FROM telegram WHERE status != 'ok' AND ts > (strftime('%s', 'now') - 3600) * 1000000000`
(column `errors`).

### Logging what you did: `log`

To find the telegrams of something that happened off the bus, e.g. a setting you changed
on the heater or the defrosting you saw outside, note it with `log` in the built-in
terminal (**Open Web UI**). It is stored in the same database:

```bash
log Modus auf Einschaltempfehlung geändert              # now, give or take 500 ms
log 8:52:23 ~2s Modus auf Einschaltempfehlung geändert   # 8:52:21 to 8:52:25
log 8:50 -10m Dampf vom Abtauen                          # 8:40 to 8:50: started before you saw it
log 2026-10-26 22:15 Warmwasser auf 50 °C                # 22:15 to 22:16 (also 26.10.2026 or 26.10.)
log                                                      # now, then asks what happened
```

- **Time** (optional): `8:52`, `8:52:23` or `8:52:23.5`, local time. Without a date, it is
  the last time the clock showed it (yesterday for a time still to come today). Without a
  time, it is the moment you press Enter: run `log` alone right when you press the
  button, and type the message at the prompt (no quoting needed there for `'`, `"` or
  `!`). The time is stored before the prompt; Enter alone keeps just the time, Ctrl+C
  removes it again.
- **Uncertainty** (optional), when it may have happened: `~1s` (or `+-1s`, `±1s`) before
  or after, `-10m` up to 10 minutes before, `+30s` up to 30 seconds after, `-10m+30s` both.
  Units `ms`, `s`, `m` (or `min`) and `h`. Without one, 500 ms before or after, or the
  whole minute for a time without seconds (`8:52` is 8:52:00 to 8:53:00).
- **Message**: the rest of the line. Put `--` before a message that starts like a time
  (`log -- 10:30 Uhr Termin`).
- `log --help` shows all of this; `log` needs **SQLite telegram log (database file)** to
  be set.

Events are not deleted after **SQLite telegram log retention** days, but the telegrams
around them are. Table `event`:

| Column | Content |
|---|---|
| `id` | row id |
| `ts` | the time given (or when Enter was pressed), integer nanoseconds since 1970-01-01 UTC |
| `ts_min`, `ts_max` | earliest and latest time it may have happened |
| `message` | what happened; empty (`NULL`) if only the time was logged |
| `logged` | when it was logged |

The view `event_local` adds the local times `time_local`, `earliest_local`,
`latest_local` and `logged_local`. Telegrams around the last event, with a minute more on
each side:

```bash
sqlite3 -box /share/ebusd/telegrams.db "
  SELECT t.time_local, t.master, t.slave, t.status
  FROM event e JOIN telegram_hex t
    ON t.ts BETWEEN e.ts_min - 60 * 1000000000 AND e.ts_max + 60 * 1000000000
  WHERE e.id = (SELECT max(id) FROM event)
  ORDER BY t.ts"
```

---

## Testing upcoming versions

Changes are collected on the `next` branch before they are released. You can install
them as a separate test app next to your regular eBUSd:

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FLukasGrebe%2Fha-addons%23channel-next)

or add `https://github.com/LukasGrebe/ha-addons#channel-next` as a repository in the app
store (⋮ → Repositories), then install **eBUSd (next)**. Every change to `next` shows up
as an update of it.

- Stop your regular eBUSd first: an adapter can only be used by one app at a time.
- The test app has its own configuration and its own config folder
  `/addon_configs/963a193d_ebusd`. Copy `mqtt-hassio.cfg` or CSV files there if you use them.
- With the same MQTT settings, both apps publish the same topics, so your HA entities keep working.
- When done: uninstall the test app, start eBUSd again and remove the repository.

Every pull request also gets a test app **eBUSd (PR #N)**: the PR has a comment with the
link. Supervisor builds it on your device, so the first install takes a few minutes.

Please report what you find in the pull request, or in an
[issue](https://github.com/LukasGrebe/ha-addons/issues) for `next`.

---

## Startup log reference

The addon logs its decisions at startup. Here is what each message means:

| Log message | Meaning |
|---|---|
| `Seeding default mqtt-hassio.cfg` | First start with `seed_mqtt_cfg: true` — file copied, `--mqttint` and `--mqttjson` added |
| `mqtt-hassio.cfg exists … seed_mqtt_cfg is true` | File already present — reminds you to set `seed_mqtt_cfg: false` to take ownership |
| `Custom --mqttint found … skipping auto seeding` | You supplied `--mqttint=` yourself; seeding and auto `--mqttjson` are skipped |
| `mqtt-hassio.cfg exists … seed_mqtt_cfg is false … no --mqttint` | File is present but unused — add `--mqttint=` or re-enable seeding |
| `Custom --mqtthost found … skipping Supervisor MQTT credentials` | External broker detected via `--mqtthost` in `commandline_options` |
| `MQTT service not available yet, retry …` | The broker is not available yet; ebusd starts once it is, or after the last retry |
| `MQTT service not available … no --mqtthost` | [Mosquitto App](https://github.com/home-assistant/addons/tree/master/mosquitto) not running after 3 retries and no manual `--mqtthost` — MQTT is disabled until the addon is restarted |
| `--configpath=… contains no CSV files` | Local configpath has no files ebusd can load; check the path |
| `Did you mean …?` | Addon found CSV files in a nearby directory and suggests an alternative |
| `--configpath ends in '…' but --configlang=…` | Language folder and `--configlang` don't match — loading one language's files while asking for another language's inline translations |
| `commandline_options entry '…' looks like multiple flags` | Two or more flags were put in a single entry — split them into separate entries |
| `Duplicate flag in commandline_options: '…'` | The same flag appears more than once |
| `DEPRECATED CONFIG FIELDS DETECTED` | Old (≤25.1) schema fields found — migrate them to `commandline_options` |
| `SQLite telegram log: converting … to the compact format of this version` | First start after updating from 26.1.9 or 26.1.10: the database is converted once (typically under a minute; it shrinks to about a third). ebusd runs meanwhile, and the telegrams it receives are written afterwards |
| `SQLite telegram log: writing telegrams to …` | The [SQLite telegram log](#sqlite-telegram-log) is running |
| `sqlite_db is set, but commandline_options contains ebusd dump options` | Remove the `--dump…` flags — the telegram log needs ebusd's dump for itself |
| `SQLite telegram log: unable to open database …` | The `sqlite_db` path is invalid or not writable; ebusd runs without the telegram log |
| `SQLite telegram log: unable to convert database …, it is unchanged` | Converting the database of an earlier version failed (e.g. disk full, damaged data). The log keeps it under another name and starts a new one, see the next lines |
| `SQLite telegram log: kept the database of the previous version as …` | The telegrams recorded so far are in that file (e.g. `telegrams.v1-20261027-091859.db`, readable as before); new telegrams go to a new database. Delete the file when you no longer need it |
| `SQLite telegram log: unable to keep the database aside and start a new one, telegrams are not recorded until the app is restarted` | Usually another program has the database open (e.g. Home Assistant's SQL integration) or the disk is full. ebusd runs normally; fix the cause and restart the app |
| `SQLite telegram log: database … is locked by another program, trying again in 60 s` | Another program is writing to the database; the logger tries again every minute, and telegrams received meanwhile are written afterwards |
| `SQLite telegram log: no data from ebusd for 60 seconds` | No bus signal, or the dump was switched off with `ebusctl dump` (run it again to switch it on) |
| `SQLite telegram log exited with code … — restarting in 10s` | The logger crashed and is restarted; telegrams in between are not recorded |
