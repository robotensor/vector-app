# Vector app

The Vector phone app for Android, for the consoles at <https://vector.robotensor.ai>. The console runs the simulation
in your computer's browser; the phone pairs with it by a QR code.

- **Bin picking:** the phone is the controller. Hold the pad and move the phone, and the gripper follows your hand
  (touch controls on a phone without AR).
- **Dexterous hands:** the phone is the camera. Stand it up facing you; it films your hand and the simulated hand
  follows it.

The app also holds your sign-in and the miner wallet.

## Install

1. Download `vector-1.0.4.apk` from the [latest release](https://github.com/robotensor/vector-app/releases/latest).
2. If Vector 1.0.3 or older is installed, uninstall it first.
3. Open the download on the phone. Android asks to allow installs from your browser or file manager: allow it once.
4. Open **Vector** and follow **Set up this phone**.

## Requirements

- Android 10 or newer.
- A phone with a camera (the front camera for Dexterous hands).
- Bin picking uses AR motion tracking (Google Play Services for AR) when the phone has it, and touch controls otherwise.
- A computer with the Vector console open in a browser.

## Check the download

```bash
sha256sum vector-1.0.4.apk
# 4bdea2e9a9dd5028c9e6035608573f320c8d8bd37c74c2957fb3ec13ebe16ced
```

Package id `ai.robotensor.vector`, version 1.0.4, signing certificate SHA-256
`20:DE:F4:6E:D3:E3:BF:9C:DC:A1:2D:3B:A4:4C:96:2E:1D:CE:FF:1B:80:50:10:63:33:EB:8A:32:2A:C8:04:67`.
