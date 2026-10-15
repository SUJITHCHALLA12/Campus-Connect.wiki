# Campus Connect

Nearby-first campus messaging over **Bluetooth Low Energy**. No internet, no servers, no accounts — open the app near another phone running it and chat.

> **Status:** v0.8 (Android). Messages are currently **plaintext** over the air; per-conversation encryption is a planned milestone, not a claim.

## How it works

Every phone runs both BLE roles at once: it **advertises** a Campus Connect GATT service and **scans** for others. When two phones find each other, a deterministic tie-break (larger advertised id connects) creates exactly one link. Messages are JSON packets, split into small BLE frames, reassembled on arrival, acknowledged, and stored locally in SQLite.

## Start here

- [[Getting Started]] — install the APK, pair two phones, start chatting
- [[Features]] — what the app can do today
- [[Architecture]] — components, data flow, decision log
- [[Protocol]] — the BLE wire protocol (GATT layout, framing, packets)
- [[Building and Releases]] — build from source, CI, release signing
- [[FAQ]] — emulators, privacy, range, updates

## Links

- Repository: https://github.com/SUJITHCHALLA12/Campus-Connect
- Latest APK: https://github.com/SUJITHCHALLA12/Campus-Connect/releases