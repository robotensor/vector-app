# Vector app

The Vector phone app for Android: the controller for the Vector Teleop console at <https://vector.robotensor.ai>.
The console runs the simulation in your computer's browser. The phone pairs with it by a QR code and streams its
motion: hold the pad and move the phone, and the gripper follows your hand. The app also holds your sign-in and the
miner wallet.

## Install

1. Download `vector-1.0.1.apk` from the [latest release](https://github.com/robotensor/vector-app/releases/latest).
2. Open it on the phone. Android asks to allow installs from your browser or file manager: allow it once.
3. Open **Vector** and follow **Set up this phone**.

## Requirements

- Android 10 or newer.
- A phone with a camera and Google Play Services for AR (ARCore).
- A computer with the Vector console open in a browser.

## Check the download

```bash
sha256sum vector-1.0.1.apk
# e7e86f936a895218915f82b2593428fe77bebf29cb90b86657f033079372fd4b
```

Package id `ai.robotensor.vector`, version 1.0.1.
