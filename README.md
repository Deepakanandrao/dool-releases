# Dool

<img src="screenshots/icon.png" width="96" alt="Dool icon">

Deep's everyday tools: one menu bar app for macOS 14 and later.

- **GPU Memory**: sets how much memory the GPU may claim, so larger local AI models run on the GPU.
- **Remote Keys**: turns Bluetooth remote buttons into keyboard keys, with single, double, triple tap and hold.
- **Audio**: lists every mic and set of speakers with a live level meter and one **Make Default** button. If macOS switches away when a dock, monitor or webcam is plugged in, Dool switches back. You can nickname devices, play a test chime, and hide the ones you never use.

Each tool can be turned off in Settings → General.

## Screenshots

| Menu bar panel | Audio settings |
| --- | --- |
| ![Menu bar panel](screenshots/panel.png) | ![Audio settings](screenshots/audio.png) |

| GPU Memory settings | General settings |
| --- | --- |
| ![GPU Memory settings](screenshots/gpu.png) | ![General settings](screenshots/general.png) |

## Download

Get the latest `Dool-<version>.dmg` from [Releases](../../releases/latest), open it and drag Dool to Applications. It's signed with Developer ID and notarized by Apple.

## Permissions

- Input Monitoring and Accessibility, for Remote Keys.
- Microphone, for Audio's live level meters. Dool never records or stores audio.

GPU Memory also needs a small helper. Install it once from Settings → GPU Memory → **Install Helper…**; macOS asks for an administrator password. The same page removes it. The helper's scripts are also attached to each release as `gpu-helper.zip` if you'd like to read them or install by hand.

This repository holds releases only.
