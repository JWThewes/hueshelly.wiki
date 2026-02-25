Using hueshelly is simple. Download a prebuilt binary from releases or build from source.

## 1) Configure and start

* Place `config.json` next to the binary. Example format: [config.json](https://github.com/JWThewes/hueshelly/blob/main/config.json)
* In `config.json`, set your `hueUser` token created on your Hue bridge. See [Hue user creation](https://developers.meethue.com/develop/get-started-2/)
* Start the binary.

hueshelly now writes logs to:

* stdout
* `hueshelly.log` in the current working directory

## 2) Check API endpoints

Assuming port `8090`:

* `http://localhost:8090/` -> HTML overview with rooms, lights, and endpoint shortcuts
* `http://localhost:8090/groups` -> full room/group + light JSON
* `http://localhost:8090/rooms` -> room list JSON
* `http://localhost:8090/lights` -> flattened light list JSON with room name

Toggle endpoints:

* Single light: `http://<host>:8090/toggle/light/<id>`
* Room/group: `http://<host>:8090/toggle/lights/group/<room-name>`

## 3) Configure Shelly I/O actions

Set your Shelly switch to detached mode and add hueshelly URLs as I/O actions for On and Off.

Single light example (ID `16`):

[[/images/singleLightIoOn.png|Image showing Shelly configuration for a single light with an I/O action for On]]

[[/images/singleLightIoOff.png|Image showing Shelly configuration for a single light with an I/O action for Off]]

Group example (room name `Küche`):

[[/images/singleLightIoOn.png|Image showing Shelly configuration for a hue group with an I/O action for On]]

[[/images/singleLightIoOff.png|Image showing Shelly configuration for a hue group with an I/O action for Off]]

## 4) Run as a systemd service on Raspberry Pi

1. Copy `hueshelly` and `config.json` to a fixed location, for example `/opt/hueshelly`.
2. Create a dedicated user (recommended):

   ```bash
   sudo useradd --system --no-create-home --shell /usr/sbin/nologin hueshelly
   sudo chown -R hueshelly:hueshelly /opt/hueshelly
   ```

3. Create `/etc/systemd/system/hueshelly.service`:

   ```ini
   [Unit]
   Description=Hue + Shelly bridge service
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   User=hueshelly
   Group=hueshelly
   WorkingDirectory=/opt/hueshelly
   ExecStart=/opt/hueshelly/hueshelly
   Restart=always
   RestartSec=3

   [Install]
   WantedBy=multi-user.target
   ```

4. Enable and start:

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now hueshelly.service
   ```

5. Check status and logs:

   ```bash
   systemctl status hueshelly.service
   journalctl -u hueshelly.service -f
   ```

## 5) Troubleshooting

### No logfile is created

* Make sure you start hueshelly from a writable directory.
* The logfile is created as `hueshelly.log` in the process working directory.
* Check permissions of the working directory/user.
* When using systemd, verify `WorkingDirectory` and `User` in the unit file.

### `/rooms` or `/lights` returns empty data

* Verify Hue bridge connectivity and `hueUser` in `config.json`.
* Open `http://localhost:8090/groups`; if this fails, bridge auth/connectivity is the root cause.

### Toggle endpoint returns errors

* Light endpoint must be numeric: `/toggle/light/16`
* Room endpoint must be URL-safe and match Hue room name exactly:
  `/toggle/lights/group/K%C3%BCche`

### Service does not start on Raspberry Pi

* Run `systemctl status hueshelly.service` for unit errors.
* Confirm `ExecStart` path is correct and executable (`chmod +x /opt/hueshelly/hueshelly`).
* Confirm `config.json` is in the configured working directory.
