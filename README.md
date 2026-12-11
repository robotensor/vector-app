# Vector app

The Vector phone app for Android, for the consoles at <https://vector.robotensor.ai>. The console runs the simulation
in your computer's browser; the phone pairs with it by a QR code.

- **Bin picking:** the phone is the controller. Hold the pad and move the phone, and the gripper follows your hand
  (touch controls on a phone without AR).
- **Dexterous hands:** the phone is the camera. Stand it up facing you; it films your hand and the simulated hand
  follows it.

The app also holds your sign-in and the miner wallet.

## Install

1. Download `vector-1.0.2.apk` from the [latest release](https://github.com/robotensor/vector-app/releases/latest).
2. Open it on the phone. Android asks to allow installs from your browser or file manager: allow it once.
3. Open **Vector** and follow **Set up this phone**.

## Requirements

- Android 10 or newer.
- A phone with a camera (the front camera for Dexterous hands).
- Bin picking uses AR motion tracking (Google Play Services for AR) when the phone has it, and touch controls otherwise.
- A computer with the Vector console open in a browser.

## Check the download

```bash
sha256sum vector-1.0.2.apk
# 6b8a5143ab8407e779b38472bfd8dc443938be90c629ecda90ef9dbd2d270bda
```

Package id `ai.robotensor.vector`, version 1.0.2.
