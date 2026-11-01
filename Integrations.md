ESPSomfy RTS is meant as much for driving your shades from other systems as from its own web page. There are four ways in:

* **HTTP commands**: one-line `shadeCommand`, `groupCommand` and `tiltCommand` requests, for scripts, Node-RED and anything else that can send a URL.
* **Socket (protocol 2)**: the websocket the web page and Home Assistant use. It does everything: commands, edits, settings, and live events as the shades move.
* **MQTT**: the device publishes its shades and groups to your broker and takes commands from it. It can also publish MQTT discovery for Home Assistant and other platforms.
* **Home Assistant**: a custom integration, installed with HACS.

> [!IMPORTANT]
> **Coming from 3.x?** Version 4.0.0 changed this page more than any release before it.
> * There is one server, on **port 80**. Ports 8081 (the HTTP API) and 8080 (the old socket) are gone. Scripts change only the port: `http://<ip>:8081/shadeCommand?...` becomes `http://<ip>/shadeCommand?...`.
> * Only `/shadeCommand`, `/groupCommand` and `/tiltCommand` remain for scripts. `/controller`, `/discovery`, `/shades`, `/groups`, `/setPositions`, `/setSensor` and the rest were removed: use the socket or MQTT for those (see [What became of the other routes](#what-became-of-the-other-routes)).
> * Home Assistant needs version **3.0.0 or later** of the integration, from [cjkas/ESPSomfy-RTS-HA](https://github.com/cjkas/ESPSomfy-RTS-HA). Older versions stop working against 4.0.0.
> * **Secure Config Only** is gone. A device set to it becomes **Secured** when it upgrades, so it asks for a login on the main page, and scripts need a token.
> * MQTT is unchanged, apart from the topics listed under [MQTT](#mqtt).

# Security
There are two security modes, set under Security in the web page.

* **None**: everything is open.
* **Secured** (a PIN or a username and password): every request needs a token, except the web page's own files, `/loginContext`, `/login` and `/upnp.xml`. Requests without a valid token are answered with `401 Unauthorized API Key`.

You get a token from [`/login`](#getputpost-login) and send it:
* on HTTP requests, in an `apikey` header;
* on the socket, as `?apikey=<token>` on the URL: `ws://<ip>/ws?apikey=<token>`.

A token is tied to the IP address of the client that logged in. It survives reboots, and stays good until the PIN or password changes. Log in again when your client's IP changes or a request comes back 401.

Failed logins are limited per IP address. After 5 failures the IP is refused for 30 seconds, and each further failure doubles that, up to 15 minutes. While refused, `/login` answers `429` with a `Retry-After` header, even for the right credentials. A successful login, or an hour without a failure, clears the count.

In either mode, the socket refuses a connection opened from another website's page (its `Origin` header doesn't name the device). Scripts and other clients that aren't browsers send no `Origin` and are not affected.

```sh
# Secured with a PIN
TOKEN=$(curl -s "http://192.168.1.50/login?pin=1234" | jq -r .apiKey)
curl -H "apikey: $TOKEN" "http://192.168.1.50/shadeCommand?shadeId=1&command=up"
```

# HTTP routes
Everything is on port 80. The command routes take their parameters in the URL or as a JSON body, with `GET`, `PUT` or `POST`.

| Route | What it is for |
|---|---|
| `GET /loginContext` | the security mode and device info, before logging in |
| `GET\|PUT\|POST /login` | gets a token |
| `GET\|PUT\|POST /shadeCommand` | sends a command to a shade, or moves it to a position |
| `GET\|PUT\|POST /groupCommand` | sends a command to a group |
| `GET\|PUT\|POST /tiltCommand` | tilts a shade's slats |
| `GET /backup` | downloads a backup file (`?attach=true` names it for a browser) |
| `POST /restore` | uploads a backup file to restore |
| `POST /updateFirmware`, `POST /updateApplication` | uploads `firmware.bin` or `littlefs.bin`, see [Updating ESPSomfy RTS](Updating-ESPSomfy-RTS) |
| `GET /upnp.xml` | the SSDP description, used by Windows' Network view and some routers |
| `ws://<ip>/ws` | the socket, see [Socket (protocol 2)](#socket-protocol-2) |

## GET /loginContext
Tells a client how to log in, and which device it found. Never needs a token.

* `type` - the security mode
   * `0` = None
   * `1` = PIN
   * `2` = Username and password
* `serverId` - derived from the ESP32's chip id, this identifies the device. It doesn't change when the IP address or hostname does.
* `version` - the firmware version
* `model` - always `ESPSomfyRTS`
* `hostname` - the device's hostname

<details>
<summary>Return Example</summary>

```json
{
  "type": 1,
  "serverId": "49E4AC",
  "version": "v4.0.0",
  "model": "ESPSomfyRTS",
  "hostname": "ESPSomfyRTS"
}
```

</details>

## GET|PUT|POST /login
Gets a token for the other routes and the socket.

### Parameters
In the URL or as a JSON body. Send the PIN under a PIN, and the username and password under a password. Under None, any request succeeds.

* `pin` - the PIN set in the security settings
* `username` - the username set in the security settings
* `password` - the password set in the security settings

`GET /login?pin=1234`

<details>
<summary>Example JSON Payload</summary>

```json
{
  "username": "myUser",
  "password": "myPassword"
}
```

</details>

### Returns
JSON

* `type` - the security mode, as in `/loginContext`
* `success` - true when the login succeeded
* `msg` - a message for people
* `apiKey` - the token, on success
* `retryAfter` - on a `429`, the seconds until this IP may try again

<details>
<summary>Return Examples</summary>

```json
{
  "type": 1,
  "apiKey": "9b92ba08950cd40451eeb41d8e137e3c35bc6dc6ed0b695f7a4724cfc0ba702f",
  "msg": "Success",
  "success": true
}
```
A wrong PIN, answered with `401`:
```json
{
  "type": 1,
  "msg": "Invalid credentials",
  "success": false
}
```
Too many failures, answered with `429`:
```json
{
  "type": 1,
  "msg": "Too many failed logins. Try again in 60 s.",
  "success": false,
  "retryAfter": 60
}
```

</details>

## GET|PUT|POST /shadeCommand
Sends a command to a shade, or moves it to a position.

### Parameters
* `shadeId` - required, the shade's id [1-32].
* `command` - the command to send. Send this or `target`. Names are case insensitive, and any of the forms separated by `|` work.
   * `m | My` - My
   * `u | Up` - Up
   * `d | Down` - Down
   * `mu | MyUp | My+Up` - My+Up
   * `md | MyDown | My+Down` - My+Down
   * `ud | UpDown | Up+Down` - Up+Down
   * `mud | MyUpDown | My+Up+Down` - My+Up+Down
   * `p | Prog` - Prog
   * `s | SunFlag` - turns the sun sensor on
   * `f | Flag` - turns the sun sensor off
   * `su | StepUp` - StepUp (80-bit only, as the thumbwheel)
   * `sd | StepDown` - StepDown (80-bit only, as the thumbwheel)
   * `t | Toggle` - Toggle (one-button garage doors and gates)
   * `fav | Favorite` - Favorite (80-bit motors that support it)
   * `Stop` - Stop (80-bit motors that support it)
* `target` - the position to move to, 0-100. Used only when `command` isn't sent.
* `repeat` - optional, how many times to repeat the frame. Left out, the shade's own repeat setting is used.
* `stepSize` - optional, 1-127, the size of a step (80-bit motors that support it).

`GET /shadeCommand?shadeId=1&command=up` - opens the shade fully.
`GET /shadeCommand?shadeId=1&target=50` - moves the shade to 50%.
`GET /shadeCommand?shadeId=1&command=prog&repeat=40` - holds Prog long enough for the motor to learn a remote.

<details>
<summary>Examples of JSON request payload</summary>

```json
{
  "shadeId": 1,
  "command": "up",
  "repeat": 2
}
```
or...
```json
{
  "shadeId": 1,
  "target": 35
}
```

</details>

### Returns
JSON

A reference to the shade: its id, name, address and settings. It doesn't hold the position: the command has only been queued when the reply goes out. Follow the movement on the socket or over MQTT.

<details>
<summary>Return Example</summary>

```json
{
  "shadeId": 1,
  "roomId": 0,
  "name": "My Awning",
  "remoteAddress": 515021,
  "paired": true,
  "shadeType": 3,
  "flipCommands": false,
  "flipPosition": false,
  "bitLength": 56,
  "proto": 0,
  "flags": 0,
  "sunSensor": false,
  "hasLight": false,
  "repeats": 1
}
```

</details>

### Errors
* `500` - no `shadeId` was sent, or no shade has that id.
* `503` - the device's command queue or the radio is full, or the radio is paused (during a frequency scan, for example). Send it again a moment later.

## GET|PUT|POST /groupCommand
Sends a command to a group, as the group's own remote. Every shade in the group that has the group linked as a remote acts on it.

### Parameters
* `groupId` - required, the group's id [1-16].
* `command` - the command to send, from the list under `/shadeCommand`. Left out, My is sent.
* `repeat` - optional, as for `/shadeCommand`.
* `stepSize` - optional, as for `/shadeCommand`.

`GET /groupCommand?groupId=1&command=up` - opens every shade in the group.
`GET /groupCommand?groupId=1&command=my` - stops the group's moving shades, and sends the stationary ones to their favorite position.

### Returns
JSON reference to the group, with its id, name, address, rolling code and settings. The errors are those of `/shadeCommand`.

## GET|PUT|POST /tiltCommand
Tilts the slats of a shade that has tilt.

### Parameters
* `shadeId` - required, the shade's id [1-32].
* `command` - the tilt command to send. Send this or `target`.
   * `m | My` - My
   * `u | Up` - Up
   * `d | Down` - Down
   * `su | StepUp` - StepUp (80-bit only, as the thumbwheel)
   * `sd | StepDown` - StepDown (80-bit only, as the thumbwheel)
* `target` - the slat position to move to, 0-100. Used only when `command` isn't sent.

`GET /tiltCommand?shadeId=1&command=up` - opens the slats.
`GET /tiltCommand?shadeId=1&command=my` - moves the slats to their favorite position, or stops them when they are moving.
`GET /tiltCommand?shadeId=1&target=35` - moves the slats to 35%.

### Returns
JSON reference to the shade, as for `/shadeCommand`, with the same errors.

## What became of the other routes
These routes were removed in 4.0.0. Here is where to find what they did.

| Removed route | Use instead |
|---|---|
| `/controller`, `/discovery`, `/shades`, `/groups` | the socket's sync, which sends every shade and group when it connects, then events as they change. MQTT has the state too, under `shades/<id>/` and `groups/<id>/`. For device info, `/loginContext`. |
| `/setPositions` | the socket's `setPositions` op, or MQTT `shades/<id>/position/set` and `tiltPosition/set` |
| `/setSensor` | the socket's `setSensor` op, or MQTT `shades/<id>/sunny/set`, `windy/set` (and the same under `groups/<id>/`) |
| `/repeatCommand`, `/setMyPosition`, `/unpairShade`, `/setRollingCode`, `/sendRemoteCommand` | the socket ops of the same name |
| shade, group and room edits, and every settings route | the socket, as the web page does |
| the GitHub update routes | download the release yourself and upload it, see [Updating ESPSomfy RTS](Updating-ESPSomfy-RTS) |

# Socket (protocol 2)
The web page and the Home Assistant integration do everything over one websocket at `ws://<ip>/ws`, on port 80. When it connects, the device sends a description of the protocol (the schema), then every room, shade and group, then events as anything changes: a shade moving, a remote being pressed, a setting being saved. A client sends ops (`shadeCommand`, `setPositions`, `setSensor`, `saveShade`, `getSettings`, and so on) and gets one reply to each.

Every message is one JSON object:

```json
{"v":2,"t":16,"id":17,"d":{"s":3,"p":40}}
```

`t` is the message type, `id` pairs an op with its reply, and the keys in `d` are short names from a dictionary the device sends in the schema. Under Secured, add the token: `ws://<ip>/ws?apikey=<token>`. At most 5 clients can be connected at once.

The full description, with the connect sequence, every op and event, and the error codes, is in [PROTOCOL.md](https://github.com/cjkas/ESPSomfy-RTS/blob/main/docs/PROTOCOL.md). For a working client to read or borrow from, see `proto.py` in the [Home Assistant integration](https://github.com/cjkas/ESPSomfy-RTS-HA/blob/main/custom_components/espsomfy_rts/proto.py).

For a simple script that only sends commands, the [HTTP routes](#http-routes) are easier. Use the socket when you need live state, or anything the HTTP routes don't do.

# Finding devices on the network
ESPSomfy RTS announces itself over mDNS as `_espsomfy_rts._tcp` on port 80, with these TXT entries:

* `serverId` - the device's id, as in `/loginContext`
* `model` - `ESPSomfyRTS`
* `version` - the firmware version
* `path` - the socket's path, `/ws`

This is what Home Assistant uses to find new devices. With **Broadcast UPnP over SSDP** turned on in the settings, the device also answers SSDP, and shows up in Windows' Network view.

# MQTT
ESPSomfy RTS publishes its shades and groups to your MQTT broker, and subscribes to topics that control them. Set up the broker under Settings, Network, MQTT. The connection is plain MQTT: choosing `MQTTS` doesn't encrypt it. Every topic below sits under the **Root Topic** you set there.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/b6c578ef-2d55-4d3a-b259-054ac99ef185)

## Published Topics
Once connected, the device publishes every topic, then publishes a topic again only when its value changes, so you can subscribe and get updates as they happen. Most are retained. A tool such as MQTT Explorer saves a lot of guessing while you work with these.

### Device
| Topic | Payload |
|---|---|
| `[root topic]/status` | `online` while the device is connected, `offline` when it isn't (the last will) |
| `[root topic]/ipAddress` | the device's IP address |
| `[root topic]/host` | the device's hostname |
| `[root topic]/firmware` | the firmware version |
| `[root topic]/serverId` | derived from the ESP32's chip id, this identifies the device |
| `[root topic]/mac` | the network adapter's MAC address (not retained) |
| `[root topic]/shades` | the ids of the configured shades, as a JSON array: `[1,2,4]` |
| `[root topic]/groups` | the ids of the configured groups, as a JSON array |

### Shades
Under `[root topic]/shades/[shadeId]/`:

| Topic | Payload |
|---|---|
| `shadeId` | the shade's id |
| `name` | the shade's name |
| `remoteAddress` | the address ESPSomfy RTS sends from for this shade |
| `shadeType` | the type of shade, see below |
| `tiltType` | the type of tilt, see below |
| `flags` | the sensor flags, see below |
| `flipCommands` | `true` when up and down are swapped |
| `flipPosition` | `true` when 100% means open rather than closed |
| `position` | the lift position, 0-100 |
| `target` | the lift position the shade is moving to. When it has stopped, this equals `position`. |
| `direction` | `-1` moving up, `0` stopped, `1` moving down |
| `tiltPosition` | the slat position, 0-100 |
| `tiltTarget` | the slat position the slats are moving to |
| `tiltDirection` | `-1` opening, `0` stopped, `1` closing |
| `mypos` | the favorite lift position, `-1` when none is set |
| `myTiltPos` | the favorite slat position, `-1` when none is set |
| `lastRollingCode` | the rolling code of the last command ESPSomfy RTS sent (not retained) |
| `sunFlag` | `1` when the sun sensor is turned on, `0` when it is off (not retained) |
| `sunny` | `1` when the motor was told it is sunny, `0` when not (not retained) |
| `windy` | `1` when the motor was told it is windy, `0` when calm (not retained) |

Positions count from open: 0 is open and 100 is closed, unless `flipPosition` is set.

`shadeType`:
* `0` = Roller Shade
* `1` = Blind
* `2` = Drapery (left)
* `3` = Awning
* `4` = Shutter
* `5` = Garage (1-button)
* `6` = Garage (3-button)
* `7` = Drapery (right)
* `8` = Drapery (center)
* `9` = Dry Contact (1-button)
* `10` = Dry Contact (2-button)
* `11` = Gate (left)
* `12` = Gate (center)
* `13` = Gate (right)
* `14` = Gate (1-button left)
* `15` = Gate (1-button center)
* `16` = Gate (1-button right)

`tiltType`:
* `0` = None
* `1` = Tilt Motor
* `2` = Integrated
* `3` = Tilt Only
* `4` = Euro Tilt

`flags`, a bitmask:
* `0x01` - the sun sensor is turned on
* `0x02` - the shade has a sun sensor
* `0x04` - demo mode
* `0x08` - the shade has a light
* `0x10` - windy
* `0x20` - sunny
* `0x40` - the light is on

### Groups
Under `[root topic]/groups/[groupId]/`:

| Topic | Payload |
|---|---|
| `groupId` | the group's id |
| `name` | the group's name |
| `remoteAddress` | the address ESPSomfy RTS sends from for this group |
| `groupType` | always `0` |
| `flags` | the sensor flags, as for a shade |
| `flipCommands` | `true` when up and down are swapped |
| `direction` | `-1` when its shades are moving up, `0` stopped, `1` moving down |
| `lastRollingCode` | the rolling code of the last command ESPSomfy RTS sent |
| `sunSensor` | `true` when at least one of its shades has a sun sensor |
| `sunFlag` | `1` when the sun sensor is turned on for at least one of its shades (not retained) |
| `sunny` | `1` when the group was told it is sunny (not retained) |
| `windy` | `1` when the group was told it is windy (not retained) |

### Rooms
Under `[root topic]/rooms/[roomId]/`, published when a room is added or saved:

| Topic | Payload |
|---|---|
| `roomId` | the room's id |
| `name` | the room's name |
| `sortOrder` | the room's place in the list |

When a shade, group or room is deleted, its retained topics are cleared.

## Subscribed Topics
ESPSomfy RTS acts on these as soon as they arrive. Publish them **without the retain flag**, and with QoS 0: a retained command is sent to the device again every time it connects to the broker, so your shades would move after every reboot. Don't publish to the topics ESPSomfy RTS publishes either; subscribe to them only.

Payloads are numbers. A value out of range is ignored.

### Shades
| Topic | Payload |
|---|---|
| `[root topic]/shades/[shadeId]/direction/set` | `-1` up, `1` down, `0` My: stops a moving shade, or sends a stationary one to its favorite position |
| `[root topic]/shades/[shadeId]/target/set` | moves the shade to this position, 0-100 |
| `[root topic]/shades/[shadeId]/tiltTarget/set` | moves the slats to this position, 0-100 |
| `[root topic]/shades/[shadeId]/mypos/set` | sets the favorite lift position, 0-100. Sending the current favorite clears it. |
| `[root topic]/shades/[shadeId]/myTiltPos/set` | sets the favorite slat position, 0-100. Sending the current favorite clears it. |
| `[root topic]/shades/[shadeId]/position/set` | sets where the shade is thought to be, 0-100, without moving it. Handy when another sensor (a tilt sensor on a garage door, a reed switch on a gate) knows the real position. |
| `[root topic]/shades/[shadeId]/tiltPosition/set` | the same for the slats |
| `[root topic]/shades/[shadeId]/sunFlag/set` | `1` turns the sun sensor on, `0` turns it off |
| `[root topic]/shades/[shadeId]/sunny/set` | `1` tells the motor it is sunny, `0` not sunny |
| `[root topic]/shades/[shadeId]/windy/set` | `1` tells the motor it is windy, `0` calm |

### Groups
| Topic | Payload |
|---|---|
| `[root topic]/groups/[groupId]/direction/set` | `-1` up, `1` down, `0` My |
| `[root topic]/groups/[groupId]/sunFlag/set` | `1` turns the sun sensor on, `0` turns it off |
| `[root topic]/groups/[groupId]/sunny/set` | `1` tells the group's motors it is sunny, `0` not sunny |
| `[root topic]/groups/[groupId]/windy/set` | `1` tells the group's motors it is windy, `0` calm |

### Sun and wind
`sunny/set` and `windy/set` send the frames a Somfy Sunis or Eolis sensor would, so you can build your own sun or wind sensor and have the motors act on it. Most motors retract when told it is windy, and stay retracted until at least 2 minutes after the first calm message. When told it is sunny they extend after 2 minutes, and retract 20 minutes after it stops being sunny. They do this only while the sun flag is on.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/a63ea9cd-db7a-4e28-bf23-06df5f0ced9f)

# MQTT Discovery
ESPSomfy RTS can also publish MQTT discovery messages, so platforms that understand them (Home Assistant's MQTT integration among them) add your shades on their own. If you use Home Assistant, the [integration](#home-assistant) does more, including groups, sun and wind sensors, and events, so prefer it. Discovery is a quick start for other platforms.

To turn it on, tick **Publish Discovery** under Settings, Network, MQTT, and fill in the **Discovery Topic** (`homeassistant` for Home Assistant).

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/d7493eb9-db0a-4504-a4b6-db9f4a794030)

Each shade is published to `[discovery topic]/cover/[shadeId]/config` as a cover, with its position and tilt. A dry contact is published to `[discovery topic]/switch/[shadeId]/config` as a switch. Groups aren't published. Deleting a shade clears its message, but turning discovery off leaves the messages on the broker: clear them there if you no longer want them.

# Home Assistant
The [ESPSomfy RTS Home Assistant integration](https://github.com/cjkas/ESPSomfy-RTS-HA) gives you covers for your shades and groups, sun and wind sensors, and events for every remote press. Install it from HACS as a custom repository, `https://github.com/cjkas/ESPSomfy-RTS-HA`. Home Assistant then finds your devices on its own, under Settings, Devices & Services.

* Firmware 4.0.0 and later needs **version 3.0.0 or later** of the integration. It still works with older firmware.
* Under Secured, Home Assistant asks for the PIN or the username and password when you add the device, and logs in again when needed.
* The integration's update entity can no longer install updates. From integration 3.0.4 it shows when a newer release is out on GitHub: see [Updating ESPSomfy RTS](Updating-ESPSomfy-RTS).
