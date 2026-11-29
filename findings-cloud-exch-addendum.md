# Addendum: cloud key-exchange (`/v1/app/exch`) — local sessions for account-bound pver≥5 cameras **without MQTT**

*Proposed contribution to this repo. Builds on `findings-v380pro-2.2.92.md`. Verified 2026-11 against a
V380/Franwell "new platform" camera (model `HsAKSMWF`, firmware `V2.0.1.4`, `pver=5`, cloud/account-bound,
no LAN-pass mode). No account secrets or device IDs are included (placeholders used), matching this repo's
convention.*

## Why this is new

`findings-v380pro-2.2.92.md` (§4–5) left the account-bound pver≥5 path open:

> *"The session key comes from vendor HTTPS `keyExchangeFromHttpsSync(accessToken, devId, …)`, possibly cached… A `pver >= 5` variant uses `callMqServiceFromHttpsSync` and `keyExchangeFromMqSocket`."*
> *"If it is ≥5 and LAN-pass mode is unavailable, local SD access may depend on vendor MQTT signalling."*

It turns out **`keyExchangeFromHttpsSync` is the whole answer** and does **not** need the MQTT wake / relay
dance at all. The cloud brokers a key exchange; the app then talks to the camera **locally on TCP 8089**
with the resulting session. This addendum gives the exact wire recipe.

**Negative result worth recording:** on this camera the MQTT "wake" path (publish the `pver≥5` call envelope
to `CID/CID{dev}/UID/UID{uid}/call`, then TSK `196872` on 8089) is a dead end. The broker delivers the
publish to the camera (EMQX cluster, PUBACK reason `0x00`), the camera is online, the envelope is byte-identical
to the official app's, clocks are in sync — yet the camera never ACKs *our* wake (it does ACK the app's), so
the TSK stays `1119 VALUE_NOT_MATCH`. The `/v1/app/exch` path below sidesteps this entirely.

## 1. The camera has a static public key in `device/list`

`getDeviceList` returns, per device, a base64 field **`public_key`** = the camera's long-term **Curve25519**
public key (32 bytes). This is the counterpart used to derive the session key locally — no per-session device
key fetch or wake is required. (`ike` and `rk` are also present; `rk` is the randKey used by the MQTT path.)

## 2. `/v1/app/exch` — cloud key exchange (`LoginHelper.keyExchangeFromHttpsAsync`)

**Endpoint:** `POST http://secret.av380.net/v1/app/exch`  (plain HTTP; host =
`HttpUtils.IOT_HTTPS_KEY_EXCHANGE_PREFIX`).

**Header:** `Signature: md5( md5(bodyJSON + timestamp) + "2021Mr" )`  (same scheme as `/v1/app/create`).

**Body:**
```json
{
  "mr": { "params": { "access_token": "<account token>", "device_id": <int> } },
  "tr": {                                 // createCommonJsonHeader(chn, 196866, id, params)
    "id": <random int>,
    "method_id": 196866,                  // METHOD_ID_KEY_EXCHANGE_REQUEST
    "chn": 1,
    "ts": <epoch_sec>,
    "params": { "cKM": "<base64>", "dS": "<base64>" }
  },
  "timestamp": <epoch_sec>
}
```
Key material (all Curve25519 / ED25519Utils semantics):
- Generate an ephemeral app keypair `(appPriv, appPub)` (`ED25519Utils.getPKeyByte()` style — 32-byte pub).
- `sKey = curve25519(appPriv, base64decode(device.public_key))` — **computed locally**, never sent.
- `cKM = base64( appPub )`  — in the app it's `xor(appPub, {0})`, i.e. appPub unchanged.
- `dS  = base64( md5bytes(appPub) XOR md5bytes(devicePub) )` — `md5bytes` = raw 16-byte digest, byte-wise XOR.

**Response:**
```json
{ "code": 1000, "msg": "ok",
  "tr": { "method_id": 196867, "data": { "sid": <int>, "secure": 2, "exp": 1800 },
          "result": { "code": 1000 } } }
```
Take `sid`. The session is now authorized for `exp` seconds (1800). `sid` increments per exch call.

## 3. Using the session on TCP 8089

Open the normal V380 IoT connection to the camera on `:8089` and send commands with
**`secureType = 2` (AES-128-CBC/PKCS7), `sessionId byte = sid`, key = `sKey`** (16-byte key = IV = first 16
bytes of `sKey`), exactly as this repo's LAN-pass sessions do after key exchange. `recFileList`, live, playback
and config all work. Verified: `recFileList` → `code 1000` + a real SD segment list.

## 4. Device settings: GET/SET_PROPERTIES

Settings are "properties" addressed by **dpid**. `Protocol.MVSPT_IOTC_DPID(cat, sub)`:
```
dpid = (cat << 16) | 0x100 | sub        // e.g. PT object-tracking: cat 6, sub 5 -> 0x60105
```

**Read — `METHOD_ID_GET_PROPERTIES_REQUEST = 197376`**, params:
```json
{ "dplist": [ <dpid>, <dpid>, ... ] }
```
Response (`197377`):
```json
{ "data": { "dplist_result": [ {"dpid":393477,"value":false,"code":1000}, {"dpid":...,"code":1114}, ... ] },
  "result": { "code": 1000 } }
```
Element codes: `1000` ok, `1114` NOT_SUPPORT, `1115` READ_ONLY, `1116` VALUE_ERROR.

**Write — `METHOD_ID_SET_PROPERTIES_REQUEST = 197378`**, params:
```json
{ "dplist": [ { "dpid": <dpid>, "value": <bool|int|string|object> }, ... ] }
```
(elements built by `DeviceConfigSetting.create{Boolean,Int,String,…}ValueJsonObj(dpid, value)`; optional `"vs"`).

Named `DPID_*` constants live in `Protocol.java`; a few mapped against a live `HsAKSMWF` (values illustrative):

| Setting | DPID constant | dpid | type |
|---|---|---|---|
| PTZ object tracking | `DPID_PT_OBJ_TRACKING_SW` | `0x60105` | bool |
| Night vision mode | `DPID_VIDEO_ISP_NIGHTVISION` | `0x80105` | int |
| Anti-flicker mode | `DPID_VIDEO_ISP_ANTI_FLICKER_MODE` | `0x80106` | int (0 off / 1 50Hz / 2 60Hz) |
| Floodlight switch | `DPID_LIGHT_FLOODLIGHT_SW` | `0x50100` | bool |
| Floodlight schedule/mode | `DPID_LIGHT_SCHEDULE` | `0x50104` | object (`defaultAction`: 0 auto/1 on/2 off) |
| Audio input (mic) volume | `DPID_AUDIO_DEV_AI_VOLUME` | `0x70100` | int |
| Audio output (speaker) volume | `DPID_AUDIO_DEV_AO_VOLUME` | `0x70101` | int (1–100) |
| Voice-prompt language | `DPID_AUDIO_LANGUAGE_TYPE` | `0x70102` | int |
| Voice prompts on/off | `DPID_AUDIO_TIPS_PROMPT_SW` | `0x70103` | bool |
| Human/object detect (this model) | — | `0x130101` | object (`{"2":0|1}`) — model-specific; `0xe0100` returns `1114` here |

Many settings the app appears to toggle via video-player calls, but SET_PROPERTIES writes them directly
(confirmed by write-then-read on a live camera). No server→app push for config changes was found
(`197380–197383` are unnamed); polling is required.

## 5. Summary of the flow (no app, no MQTT, no LAN password)

```
accountLogin -> token
getDeviceList -> device_id, public_key (static Curve25519)
sKey = curve25519(appPriv, public_key)                     # local
POST http://secret.av380.net/v1/app/exch  (Signature ...)  -> sid
TCP <camera-lan-ip>:8089, secureType 2, sid, sKey          -> GET/SET_PROPERTIES, recFileList, live, ...
```

Credit: this builds directly on `findings-v380pro-2.2.92.md`; the LAN framing, `secureType 2` cipher, and
Curve25519 session details there are what made the 8089 side work once the cloud exchange produced `sid`/`sKey`.
