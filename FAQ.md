# FAQ

**Can I test it on an emulator?**
No — BLE doesn't work on emulators. Use two physical Android phones.

**Is it end-to-end encrypted?**
No. v1 messages are plaintext over the air. Per-conversation encryption (ECDH + AES-GCM) is a planned milestone (M2), not a claim.

**How far apart can the phones be?**
Classic BLE range, roughly 10–30 m. There is no mesh relaying yet.

**Why does BLE only carry small files?**
BLE throughput is low — each frame is a separate GATT write — so BLE transfers are capped at 1 MB. Larger files go over Nearby Connections / Wi-Fi Direct first instead, with BLE as the fallback for small files.

**Why did updating once wipe my chats?**
The first stably-signed build had a different signature from the old debug-signed builds, so Android required one uninstall + reinstall. Every build after that updates in place and keeps your data.

**Do messages work when the app is in the background?**
Not yet — chats work while the app is open.

**Can someone out of range still get my group message?**
No. A member out of range when a group message is sent simply misses that message — there is no server to hold it.

**Why does my friend see my initials instead of my profile photo?**
The profile photo setting is local-only for now — photos are not transmitted over BLE yet.

**Does it need internet?**
No. v1 is pure device-to-device over BLE. An internet relay for distant users is a later milestone.

**iOS?**
Planned (M5). Android only for now.