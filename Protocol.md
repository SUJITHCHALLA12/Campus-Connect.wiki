# Protocol

The BLE wire protocol, v1. Source of truth in the repo: `docs/PROTOCOL.md`. Both phones implement it identically; there is no client/server asymmetry beyond the BLE central/peripheral roles.

## Roles

Every phone runs **both** BLE roles simultaneously:

| Role | What it does |
|---|---|
| Peripheral | Hosts the Campus Connect GATT service, advertises it |
| Central | Scans for the service, connects to nearby phones |

Exactly **one** BLE link exists per pair of phones. Tie-break: the phone whose advertised short id compares **greater** (lexicographically) connects as central; the other side only accepts the incoming link.

## GATT layout

Service UUID: `f2a7b1c0-9d3e-4f5a-8b6c-1d2e3f4a5b6c`

| Characteristic | UUID | Direction | Properties |
|---|---|---|---|
| RX | `f2a7b1c1-9d3e-4f5a-8b6c-1d2e3f4a5b6c` | central → peripheral | write, writeWithoutResponse |
| TX | `f2a7b1c2-9d3e-4f5a-8b6c-1d2e3f4a5b6c` | peripheral → central | notify |

The central subscribes to TX notifications immediately after connecting, then sends HELLO on RX. The peripheral answers HELLO on TX.

## Advertising

Name format: `CC:<shortId>:<displayName>` (display name clipped to 10 chars; the stack may truncate further — the full identity always comes via HELLO). The service UUID is included in the advertisement so scanners can filter. `shortId` = first 8 hex chars of the phone's random user id.

## Framing

Packets are JSON (UTF-8), then split into frames because a BLE ATT payload is tiny (20 bytes at MTU 23, ~509 at MTU 512):

```
[0]    0xCC            magic
[1]    0x01            version (bit 7 reserved: future "encrypted" flag)
[2..9] 8 random bytes  message id (lets interleaved messages reassemble)
[10]   uint8           total chunk count (1..255)
[11]   uint8           chunk index (0-based)
[12..] payload bytes
```

The sender queries the real ATT limit after connect and sizes chunks as `limit − 12` bytes. MTU 512 is requested; if negotiation fails, chunking still works at the 20-byte minimum. Incomplete assemblies expire after 30 s. Unknown magic/version frames are dropped.

## Packets

```jsonc
// hello — first packet on every link, both directions
{"t":"hello","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"sid":"<shortId>"}

// msg — a chat message
{"t":"msg","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"text":"hello"}

// groupMsg — a message to a group chat (fan-out: one copy per member)
{"t":"groupMsg","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"text":"hi all","gid":"<group uuid>","gname":"Study Group","members":{"<userId>":"<display>"}}
```

```jsonc
// ack — delivery acknowledgement for a msg id
{"t":"ack","id":"<msg uuid>","from":"<userId>","name":"<display>","ts":123}

// bye — graceful teardown notice (optional)
{"t":"bye","id":"<uuid>","from":"<userId>","name":"<display>","ts":123}

// fileStart — begins a file transfer (id = transfer id)
{"t":"fileStart","id":"<transfer uuid>","from":"<userId>","name":"<display>","ts":123,"fileName":"photo.jpg","fileSize":184320,"mime":"image/jpeg"}

// fileChunk — one chunk: base64 of up to 1 KB raw bytes
{"t":"fileChunk","id":"<transfer uuid>","from":"<userId>","name":"<display>","ts":123,"seq":0,"data":"<base64>"}

// fileEnd — ends a file transfer; receiver assembles + saves it
{"t":"fileEnd","id":"<transfer uuid>","from":"<userId>","name":"<display>","ts":123}

// edit / delete / react
{"t":"edit","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"text":"fixed","editId":"<edited msg uuid>","gid":"<group uuid, if group>"}
{"t":"delete","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"deleteId":"<deleted msg uuid>","gid":"<group uuid, if group>"}
{"t":"react","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"reactId":"<msg uuid>","reactEmoji":"❤️","gid":"<group uuid, if group>"}

// msg / groupMsg may also carry a reply quote and/or the forwarded flag
{"t":"msg","id":"<uuid>","from":"<userId>","name":"<display>","ts":123,"text":"got it","replyTo":"<quoted msg uuid>","replyText":"<quoted text>","replyName":"<quoted sender>","fwd":true}
```

On receiving `msg`, the receiver stores it and replies `ack`. On receiving `groupMsg`, the receiver creates the group locally if it has never seen the id (from `gname` + `members`), stores the message, and replies `ack`.

File transfers: each `fileChunk` packet is itself split into frames by the codec. The receiver collects chunks per transfer id; on `fileEnd` it verifies every chunk arrived and the total byte count matches `fileSize`, saves the file under the app documents `received/` folder, stores one file message (kind `voice` when the mime type is `audio/*`), and replies `ack` with the transfer id. Incomplete or corrupt transfers are dropped. On the BLE path, files are capped at **1 MB** — larger files go over Nearby Connections / Wi-Fi Direct first, and are only refused on the sender side when no fast path is available.

## Security status (v1)

**Plaintext.** Anyone in radio range running a BLE sniffer can read messages. The version byte exists so a future revision can negotiate ECDH + AES-GCM per conversation without changing the framing. Do not describe v1 as end-to-end encrypted.