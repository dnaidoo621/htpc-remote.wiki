# TV and IR Control

Glide can drive more than the HTPC. Add a **Tuya / Smart Life IR blaster** — Vizia, Avatto, MOES and the many rebadges of the same hardware — and your phone gets a **TV tab** beside the PC tab.

---

## What you need

| | |
|---|---|
| Hardware | Any Tuya/Smart Life Wi-Fi IR blaster (~$11–50) |
| Placement | Line of sight to the TV's IR receiver |
| Account | A free [iot.tuya.com](https://iot.tuya.com) cloud project, one time |

The blaster needs Wi-Fi; **your TV does not.** That's the whole point — it works on a TV that has never been on your network, and with the TV switched off.

---

## Setting it up

All from the phone. No terminal, no editing JSON.

**1. Add the TV in Smart Life first**

Open the Smart Life app, add your TV to the IR blaster, and pick your brand. This tells the hub which codeset to use — Glide reads that configuration, it doesn't replace it.

**2. Create a Tuya cloud project**

At [iot.tuya.com](https://iot.tuya.com): **Cloud → Development → Create Cloud Project**.

- Industry: *Smart Home*, Development Method: *Smart Home*
- Data Centre: **Central Europe** for a South African or European Smart Life account; *Singapore* and *Western America* are the other common ones

Then **Devices → Link Tuya App Account → Add App Account** and scan the QR with Smart Life. Copy the **Access ID** and **Access Secret** from the project Overview.

**3. Run Setup in Glide**

1. Tap the **gear** in the device tab strip
2. **Show code on TV** — a six-digit code appears on the TV screen
3. Type it into the phone
4. Enter your Tuya credentials → **Find my devices**
5. Pick your TV from the list → **Save**

The device tab appears immediately. No restart.

> **Why a code on the TV?** Anyone who scans Glide's QR can drive the HTPC — that's fine for a remote, but not for a screen that displays cloud credentials. Requiring a code read off the TV limits setup to whoever is physically in the room.
>
> Being precise about what that does and doesn't do: it gates who can *start* setup. It does **not** encrypt your LAN. Glide is served over plain HTTP, so credentials cross the network in the clear. They're stored on the HTPC at mode `600` and are never sent back to the browser — `/setup/config` returns `has_local_key: true`, never the key itself.

---

## The two transports

Glide talks to the hub two ways and picks automatically.

| | Local (LAN) | Cloud |
|---|---|---|
| Speed | ~20 ms | ~200–500 ms |
| Works offline | ✅ | ❌ |
| Needs a Tuya subscription | ❌ | ✅ IoT Core, **which expires** |
| Needs stored codes | ✅ | ❌ |

Local is tried first for any action that has a stored code, falling back to the cloud automatically. Because a code can only be stored if the local path works, a hub that can't send locally never accumulates any — so it quietly runs entirely on the cloud with nothing to configure.

The IoT Core subscription expiring is the main reason to bother with local codes: when it lapses, the cloud transport stops and only local codes keep working.

---

## Getting local codes

Two routes, both in the TV tab.

### Load LG — one tap, no remote needed

Synthesises 23 codes from published LG NEC values. Works even if your hub can't capture, and needs no working physical remote.

This is trustworthy rather than hopeful: a frame captured from a real LG remote decoded to `0x20DF02FD`, **byte-identical** to the synthesised `up`.

For a non-LG TV, add its NEC codes to `KNOWN_CODES` in `server/devices/tuya_ir.py`:

```python
KNOWN_CODES = {
    "lg": {"power": 0x20DF10EF, "volume_up": 0x20DF40BF, ...},
    "samsung": {...},
}
```

### Teach — capture from a physical remote

Tap **Teach**, tap a button, then press the matching key on your remote pointed at the hub. Captured buttons get a teal dot. Tap a learned button again to forget it.

**This requires a hub that can report captures, and many can't.** See below.

---

## What the TV tab looks like

| | | |
|---|---|---|
| ![Nav](https://raw.githubusercontent.com/dnaidoo621/htpc-remote/main/docs/screen-phone-tv.png) | ![Media](https://raw.githubusercontent.com/dnaidoo621/htpc-remote/main/docs/screen-phone-tv-media.png) | ![Power](https://raw.githubusercontent.com/dnaidoo621/htpc-remote/main/docs/screen-phone-tv-power.png) |
| **Nav** — d-pad, Back/Home/Menu, quick row | **Media** — transport, volume, channel | **Power** — discrete On, Toggle, HDMI 1–4 |

Teal dots mark buttons that have a local code stored.

## Supported actions

Power (toggle **and** discrete on), volume ±, mute, channel ±, d-pad with OK / Back / Home / Menu / Exit, transport (play / pause / stop / rewind / forward), and direct **HDMI 1–4** selection.

`power_on` and the HDMI keys are **idempotent** — they set a state rather than flipping one. That matters because IR is one-way: Glide can't know whether the TV is on or which input it's using. "Turn on and switch to the HTPC" is reliable; "toggle power" desyncs the moment someone uses the physical remote.

---

## Known hardware quirks

These cost real debugging time. Written down so they don't have to again.

### `tinytuya` omits a field this hardware requires

Its DP 201 payload leaves out `"delay"`:

```json
{"control":"send_ir","head":"","key1":"1<code>","type":0,"delay":0}
```

Without it, affected hubs **accept the write, acknowledge it with `retcode=0`, and silently discard it.** A dropped command is indistinguishable from a delivered one.

Glide talks DP 201/202 directly with the correct payload instead of using `IRRemoteControlDevice`. Credit to [make-all/tuya-local](https://github.com/make-all/tuya-local) for documenting the correct shape.

### Many hubs cannot report a capture

Some blasters send perfectly but never report what they hear. Symptoms: Teach always times out no matter how long the window or how many times you press; status polling returns error 900; nothing is ever pushed on DP 202.

On one measured device, 150 seconds of passive listening across confirmed physical presses produced **zero frames**. Use **Load LG** instead.

### Library codesets aren't downloadable

Choosing "LG" in Smart Life stores a *pointer* to a codeset on Tuya's servers, not codes on the hub. `learning-codes` returns `[]` and every raw-code endpoint 404s. That's why the cloud transport has to exist at all.

### Success responses mean nothing

Tuya's cloud returns `result: true` and the local protocol returns `retcode=0` for commands that never emit any infrared. **Only the TV physically reacting proves anything.** When testing, watch the screen — and make sure it's actually switched on, since volume commands on a sleeping TV look identical to a broken integration.

---

## Config file

Setup writes `~/.config/htpc-remote/devices.json` (mode `600`; override the path with `HTPC_REMOTE_DEVICES`). A commented template lives at `packaging/devices.example.json`.

```json
{
  "devices": [{
    "id": "tv",
    "name": "LG TV",
    "type": "tuya_ir",
    "hub_id": "bfXXXXXXXXXXXXXXXXXX",
    "remote_id": "bfYYYYYYYYYYYYYYYYYY",
    "category_id": 2,
    "host": "192.168.1.50",
    "local_key": "XXXXXXXXXXXXXXXX",
    "version": 3.5,
    "local_control": true,
    "cloud": {"region": "eu", "api_key": "...", "api_secret": "..."},
    "codes_file": "ir_codes.json"
  }]
}
```

An absent or malformed file simply means no extra devices — the HTPC keeps working exactly as before.

> **`local_key` changes whenever you re-pair the hub** in Smart Life. If the TV tab stops working after re-pairing, re-run Setup.

---

## See also

- [[Adding Devices]] — the Setup screen in detail
- [[Troubleshooting]] — when the TV tab doesn't respond
- [[Architecture]] — how the device layer fits together
