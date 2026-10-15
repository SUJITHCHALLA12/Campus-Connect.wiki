# Getting Started

## What you need

- Two **physical Android phones** (BLE doesn't work on emulators)
- The Campus Connect APK on both phones — get it from [Releases](https://github.com/SUJITHCHALLA12/Campus-Connect/releases)

## Install

1. Download `campus-connect.apk` from the latest release onto each phone and install it.
2. Open the app and enter a display name (first run only).
3. Grant the Bluetooth permissions when asked (scan / advertise / connect, plus location on Android ≤ 30).
4. If Bluetooth is off, a "Turn on Bluetooth?" popup appears — **Turn on** opens system Bluetooth settings; **Not now** leaves a tap-to-turn-on banner.

## Pair and chat

1. On each phone, tap **+ → Pair with nearby**.
2. Each phone should list the other within ~10 seconds. Tap it to open a 1:1 chat.
3. Send messages both ways — each shows a double tick when delivered.

## Groups

Tap **+ → Create group**, pick members (people you've chatted with or are currently linked to), name the group, and send. Group messages fan out to every member over their 1:1 BLE link. A member out of range when a message is sent simply misses that message — there is no server to hold it.

## Updating

On launch the app checks `version.json` on the repo's main branch; when a newer release is out it offers an **Update** popup that opens the Releases page. Updates install over the old app and keep your chats — see [[Building and Releases]] for why.