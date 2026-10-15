# Architecture

Stack: **Flutter + Dart, Android-first, BLE-first, no web client, no internet backend in v1.**

## Decisions

| Decision | Rationale |
|---|---|
| Flutter + Dart, Android-first | Single codebase; iOS later |
| BLE-first, no web client | Web messaging can't do nearby radio; the product's core is offline nearby chat |
| No internet backend in v1 | v1 is pure device-to-device; an internet relay for distant users is a later milestone |
| `bluetooth_low_energy` package | `flutter_blue_plus` is central-role only — a two-phone chat needs each phone to advertise too |
| sqflite local store | No server ⇒ the database is the message store |
| Plaintext v1, crypto as explicit milestone | Shipping the transport first, then adding ECDH + AES-GCM |

## Component map

```
lib/
  main.dart            bootstrap: DB → identity → repository → BLE → UI
  app.dart             MaterialApp + aquatic "liquid glass" theme
  core/                identity, constants, theme
  ble/                 protocol, frame codec, BLE transport
  data/                models, sqflite database, chat repository
  ui/                  onboarding, home, 1:1 + group chat screens,
                       create-group, nearby sheet
android/               Android scaffold, BLE permissions, self-bootstrapping gradlew
docs/                  PROTOCOL.md, ARCHITECTURE.md
```

## Startup flow

`main()` creates the service instances, then `runApp` immediately — the splash screen (logo + animated gradient loading bar) shows while `AppBootstrap` opens the database and loads the identity. Once ready, the app routes to the welcome screen ("Dive in" — first run) or straight to chats. BLE starts when the home screen boots.

## Data flow (sending "hi")

1. `ChatScreen` builds `BlePacket.msg` → `ChatRepository.saveOutgoing` (status: sent)
2. `BleChatService.sendTo(peerUserId, packet)` → frames → GATT write/notify
3. Peer's `BleChatService` reassembles → `_handlePacket` → emits on `incoming` and replies `ack`
4. Peer's `ChatRepository` stores the message (unread+1 unless chat open)
5. Sender's repository gets the `ack` → `markDelivered` → double tick in UI

## Link lifecycle

- Scan finds `CC:<shortId>:<name>` advertisements with our service UUID
- Larger shortId connects as central (tie-break ⇒ exactly one link)
- Central: MTU request → discover GATT → subscribe TX → send HELLO on RX
- Peripheral: first RX write must be HELLO → creates link → answers HELLO on TX
- Disconnect (either side) → link removed; rescan reconnects automatically

## Groups

There is no group link — groups are fan-out over 1:1 links. The creator picks members and the repository stores the group (id, name, member map, last message, unread). Sending a group message writes one `groupMsg` packet to each member over their 1:1 link; the first ack flips it to delivered. The packet carries the group id, name and full member map, so a receiver who has never seen the group creates it locally on first message.

## Voice messages

Voice notes are file transfers with an audio mime type — no new packet type. Recording produces an .m4a file that travels as `fileStart` / `fileChunk` / `fileEnd` with `mime: audio/m4a`, stored with kind `voice`, rendered as a play/pause bubble.

## Reconnect + resend

A BLE peripheral stops advertising while connected and does not resume on its own — so after a disconnect the other phone could never re-discover this one. Now the transport restarts advertising on every peripheral-side disconnect, and a 10 s sweep retries unlinked, still-advertising peers (tie-break winner dials). Manual reconnect: tap "Out of range · Tap to reconnect" in a 1:1 chat.

## Known limitations (v1)

- Android only; BLE doesn't work on emulators — test on 2 physical phones
- Plaintext over the air (see milestones below)
- No background operation yet: chats work while the app is open
- Range is classic BLE (~10–30 m); no mesh relaying yet

## Milestones

- **M1** — BLE chat MVP ✅
- **M2** — Privacy hardening: X25519 ECDH per conversation + AES-GCM frames, frame version bump, key storage in platform keystore
- **M3** — Group chat (local group sessions over the same transport)
- **M4** — Internet relay (optional): retained Supabase project as store-and-forward relay for distant users; BLE stays the nearby path
- **M5** — iOS support

Full decision log: `docs/ARCHITECTURE.md` in the repo.