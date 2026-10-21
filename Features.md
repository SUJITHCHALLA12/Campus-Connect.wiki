# Features (v0.8)

## 1:1 chat

- Text messages with delivery acknowledgements (single tick sent, double tick delivered)
- Tap-to-resend for failed messages — the failed row is replaced by a fresh send, so no duplicates
- Reconnect: if a peer goes out of range, tap **Out of range · Tap to reconnect**; the app also retries automatically

## Group chats

- Create groups from people you've chatted with or are currently linked to
- Messages fan out to every member over their 1:1 BLE link
- If group creation fails, the real error is shown instead of silently doing nothing
- File/voice forwarding to groups is not built yet

## Files and voice

- Image + file buttons in the composer; larger files go over Nearby Connections / Wi-Fi Direct first, with BLE as the fallback for small files (chunked `fileStart` / `fileChunk` / `fileEnd` packets)
- Received files save to the app's documents `received/` folder and open with a tap
- Tap-to-record voice notes (60 s cap) sent as audio file transfers, with a play/pause bubble

## Message actions

Long-press a message to open a popup **anchored at the message**:

- Quick reactions (👍 ❤️ 😂 😮 😢 🙏) plus a **+** opening a full reaction grid
- Reply, Copy, React, Edit, Forward, Info, Delete

Details: replies carry a quote (slide any bubble to reply); Edit is limited to your own text messages within 5 minutes of sending and marks the message edited; Delete for me removes the local copy, Delete for everyone sends a delete packet the receiver applies only if you are the author; forwarded messages carry a label.

## Live distance

The 1:1 chat header shows the peer's estimated distance, refreshed every 30 s from the smoothed advertisement RSSI. BLE cannot measure true distance — walls, bodies and reflections shift RSSI — so the number is an estimate.

## Profile

- Profile tab: display name, and a profile photo setting (Choose / Change / Remove)
- The photo is **local-only** for now — other phones still see your initials avatar

## Startup

- Bluetooth "Turn on?" popup when Bluetooth is off
- In-app update check on launch (see [[Getting Started]])