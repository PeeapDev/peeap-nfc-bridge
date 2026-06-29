# Peeap NFC Bridge

The local bridge that connects a USB NFC card reader (e.g. **ACR122U**) to the
**Peeap POS** running in the browser. It runs quietly in the background on the
terminal and exposes the reader to the POS over `127.0.0.1:7878`.

## Download & install — Windows, one click, no admin

**➡ [Download the installer](https://github.com/PeeapDev/peeap-nfc-bridge/releases/latest/download/peeap-nfc-bridge-setup.exe)**

1. Plug in the USB NFC reader.
2. Run **`peeap-nfc-bridge-setup.exe`**.
3. Done — the Peeap POS header shows **NFC Connected**.

It **auto-starts at every login** and is fully self-contained (ships its own
Node runtime), so the terminal needs nothing else installed. It listens **only
on `127.0.0.1:7878`**, so it is never exposed to the network.

## Uninstall
Run `uninstall.ps1` in `%LOCALAPPDATA%\PeeapNfcBridge`, or remove "Peeap NFC
Bridge" from your Startup apps.

## Troubleshooting
- **"No Reader"** in the POS → the reader isn't plugged in or its driver hasn't
  loaded yet. Unplug/replug; the bridge picks it up automatically.
- **"NFC Offline"** → the bridge isn't running. Re-run the installer.
