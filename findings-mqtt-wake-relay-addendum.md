# Addendum: the `pver≥5` MQTT wake + relay transport (byte-exact)

*Companion to `findings-cloud-exch-addendum.md` and `findings-v380pro-2.2.92.md`. This documents the
**remote/relay** path (the repo's "cloud relay mode — in progress"): how the official app wakes a camera
over the vendor MQTT broker and reaches it through a TRS relay. Verified byte-for-byte against captured app
traffic on a V380 `HsAKSMWF` (`pver 5`) in 2026-11. Placeholders used for account/device values; protocol
constants (salts etc.) are shown because they are required to reproduce the wire format.*

> When the camera is reachable on your LAN, prefer `/v1/app/exch` (other addendum) — it needs none of this.
> This path matters for **off-LAN / remote** access (reach the camera through the vendor TRS relay), and it
> is also simply the full map of the `pver≥5` signalling. **Caveat / negative result at the end.**

## 1. Broker auth — `/v1/app/login`

`POST https://<dev.mqsl>/v1/app/login?signature=<sig>&timestamp=<ms>`  where `dev.mqsl` is the device's
**regional** host from `device/list` (NOT the default `gmdev.*`). Body `{"UID":<uid>,"atoken":"<token>","pver":3}`;
`sig = md5( md5(bodyJSON + "oplatformV1") + <ms> )`. Response `{"code":5600,"data":{"cid","user","pass",
"url":"mqtts://<broker>:4883","expired":<sec>}}`.

Gotcha: the **plain account access-token returns `5607` "token expiration"**. The app first refreshes it via
`flwe.av380.net /user/login` → `/user/get-new-token` and uses the **refreshed** token here. (`/user/*` sign =
`md5(sorted("k=v&..") + "hsshop2016")`.)

MQTT5 `CONNECT`: clientId = the returned `cid` (form `UID<uid>`, no suffix), username/password = `user`/`pass`,
clean start, keepalive 10, Session-Expiry-Interval 0. The app `SUBSCRIBE`s (one packet, 5 filters):
`UID/UID<uid>/+/+/call`, `UID/UID<uid>/CID/+/status`, `UID/UID<uid>/CID/+/info`,
`$SYS/brokers/+/clients/CID<dev>/connected`, `$SYS/brokers/+/clients/CID<dev>/disconnected`.
The broker is **EMQX (clustered)**; a device's current node is queryable:
`POST http://<nfmnclistatus host>:8080/v1/client/status {"clientid":["CID<dev>"]}` →
`{"data":[{"cid","ol_node":"emqx@…","off_node","rs","node"}]}`.

## 2. The wake envelope (`MessagePayloadTools.newMessageLoad`)

Published as a plain **QoS1 PUBLISH** (no MQTT5 Response-Topic) to **`CID/CID<dev>/UID/UID<uid>/call`**.
Payload bytes:

```
[0]      0x02                      (constant marker)
[1]      b2                        (0 for wake)
[2..5]   int32  TOTP   little-endian
[6..7]   int16  0      little-endian   (receiver reads this as an extension/props length; 0)
[8..]    AES-128-CBC/PKCS7( jsonUTF8, key = iv = aesKey )
```

Key derivation (all verified by decrypting real captured app wakes):
```
totpKey = SHA1( rk + "2025&N+E+W" + dev + "=" + uid )           # rk = device randKey from device/list
TOTP    = RFC6238( key=totpKey, time=floor(currentTimeMillis()/1000), step=30, digits=6, HMAC-SHA1 )
aesKey  = iv = MD5( rk + "D" + dev + "U" + uid + TOTP )          # MD5 = raw 16 bytes; TOTP as integer, no leading zeros
```
The receiver rebuilds `aesKey` from the TOTP **carried in the header** (so decryption does not depend on the
reader's clock); the app's own `±step` freshness check is a no-op, but device firmware may still reject stale
TOTPs — generate it from a synced clock.

Wake JSON (`createCallInWakeUp`):
- **LAN:** `{"call":1,"mid":0,"ctx":{"id":1,"auth":{"uuid":"<uuid4>","pubKC":"<base64 appPub>"}}}`
- **Relay:** `ctx` = `{"turn":{"host":<domain||trs_ip>,"port":<trs_port>,"hdl":<channel_handle>},"auth":{...}}`

`pubKC` = base64 of the **32-byte Curve25519 public key** (`ED25519Utils.getPKeyByte()`), i.e. the raw point.

**Camera ACK** (what the app waits for before the TSK): same envelope, TOTP echoed, on
**`UID/UID<uid>/CID/CID<dev>/call`**, decrypting to
`{"call":2,"mid":0,"ctx":{"id":1,"result":{"code":1000}}}`. (Note the ACK topic is `UID`-rooted while the wake
is `CID`-rooted; the aesKey’s `"D"/"U"` order follows the topic segment order.)

## 3. Relay (TRS) transport — reaching the camera off-LAN

1. **Dispatch** `POST http://<dispatch host>/api/v1/get_stream_server {"dev_id":<int>,"platform":20001,
   "timestamp":<sec>,"sign":SHA1("dev_id=<int>&platform=20001&timestamp=<sec>hsdata2022")}` →
   `{"data":[{"ip","domain","tp":{"call_port","trans_port":32100}}, …]}`.
2. **Channel** — two variants, both signed `Signature = md5( md5(body+ts) + "2021Mr" )`:
   - `POST http://<host>:<call_port>/v1/app/create {"mr":{"params":{"access_token","device_id"}},"timestamp"}`
     → `{"code":1000,"mr":{"result":{"trs_ip","trs_port":32100,"channel_handle","channel_token","uuid"}}}`
     (`1012` = device offline). Returns a server **uuid** (used for the relay wake/TSK).
   - `POST http://<host>:<call_port>/v1/app/call {"mr":{"params":{"access_token","device_id","call":<callType>}},
     "timestamp"}` — the **call signal** (rings the camera). `callType` per `Protocol`: KEY_EXCHANGE 1, LIVE 2,
     REC_SEARCH 3, REPLAY 4, DOWNLOAD 5, GET_CONFIG 6, SET_CONFIG 7, FILE_LIST 11. Returns the same channel fields.
3. Publish the **relay wake** (`ctx.turn` with `trs_ip/trs_port/channel_handle` and the server `uuid`).
4. Connect TCP `trs_ip:trs_port` and send the **forward-attach** header (1500 bytes):
   `[int32 1100][int32 dev][int32 channel_handle][channel_token ascii ≤36]` → 64-byte reply
   `[int32 1101][int32 1000]` on success.
5. Every IoT frame to/through the relay is wrapped: `[int32 1200][int32 innerLen][56 zero bytes] + <IoT frame>`;
   inbound may or may not carry the 1200 header — be tolerant.

## 4. Key exchange (TSK, method `196872`) — LAN or over the relay tunnel

Plain (`secureType 0`) request on the 8089/relay socket:
`{"id":<rand>,"chn":1,"method_id":196872,"ts":<sec>,"params":{"uuid":"<same uuid>","cS":"<base64 sha256(appPub)>"}}`.
`cS` is a **commitment** to the app pubkey (the pubkey itself arrives via the MQTT wake). Success:
`{"data":{"pubKC":"<base64 devicePub>","sid","secure":2,"exp":1800},"result":{"code":1000}}`;
`sKey = Curve25519(appPriv, base64decode(pubKC))`. **`1119 VALUE_NOT_MATCH`** = the device has no registered
appPub for that `uuid` (i.e. it never accepted the wake).

## 5. Caveat / negative result (account-bound cameras)

On the tested account-bound `pver 5` camera, the **MQTT wake is not reliably acked**, so the TSK stays `1119`:
- The envelope is byte-identical to the official app's (verified by decrypting real app wakes + the camera's ACK
  with the recipe above).
- The broker **delivers** our publish (EMQX PUBACK reason `0x00`, i.e. a matching subscriber — the camera — exists;
  an unauthorized topic returns `0x87`), the camera is `online`, clientId/user/pass are valid, clocks are in sync.
- Yet the camera ACKs the **app's** wake and not ours. Ruled out: broker node (cluster; all backends behave the
  same), TOTP (algorithm byte-identical, clock skew 0), clientId collision, CONNECT properties, subscriptions.
- The `/v1/app/call` signal **does** make the camera dial the relay and answer the TSK — but with `1119`, because
  the app-pubkey was never registered (no accepted wake). The distinguishing factor is not visible on the wire;
  it appears to be a device-firmware/cloud trust decision.

**Practical conclusion:** for these cameras use `/v1/app/exch` (other addendum) for local sessions. The MQTT
wake + relay map above is accurate and useful for the remote transport and for anyone who can get the wake
accepted (e.g. non-account-bound firmware, or if the acceptance rule is identified).
