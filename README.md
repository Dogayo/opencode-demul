# Opencode-Demul

<img width="900" height="567" alt="demo" src="https://github.com/user-attachments/assets/ea5c5be1-c66d-4adc-a0d4-cc3878660152" />

<br>

View and control Android emulators or connected Android devices from OpenCode Desktop on
Windows, Linux, and macOS, and iOS simulators on macOS.

> **Fork note:** this fork is based on upstream v0.4.0. It exists to make device startup
> explicit and to support connected Android devices. See [Fork changes](#fork-changes).

## Fork changes

Forked from [viralcodex/opencode-demul](https://github.com/viralcodex/opencode-demul) at v0.4.0.

Why this fork exists:

- Upstream booted the first device as soon as the Device panel opened and also on every
  platform switch, with no Start button.
- Upstream listed only Android emulators; a phone connected over USB was filtered out
  because discovery kept only `emulator-*` serials.

What changed:

- The panel only scans when opened. Picking a platform or device does not boot or attach
  anything.
- **Start** opens the selected device; **Stop** releases the attachment without powering the
  device off.
- Android discovery reads `adb devices -l`, lists USB/TCP devices by serial and model, and
  keeps them beside AVDs.
- Opening a connected phone adopts its adb serial and never tries to boot it as an AVD. A
  disconnected or unauthorized phone gets an explicit error.
- Tests cover physical-device discovery and opening; documentation is updated.

## Requirements

- OpenCode Desktop compatible with plugin SDK 2.2.2, using a local server.
- Node 22.19+ on the 22.x line, or Node 24+, with npm.
- Android SDK Platform-Tools. For emulators, the Android Emulator, a configured Android Virtual Device, and
  hardware virtualization enabled. A physical Android device also works over USB or adb over TCP with USB
  debugging enabled; an AVD and the Emulator package are not required for it.
- For iOS (macOS only): Xcode with an iOS Simulator runtime, selected with `xcode-select`.

Set `ANDROID_HOME` or `ANDROID_SDK_ROOT` if your SDK is outside the standard Android Studio location.
Set `OPENCODE_DEVICE_NODE` to your Node executable if the desktop cannot find it.

## Install

Add this entry to your OpenCode configuration.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["github:Dogayo/opencode-demul#fix/device-start-stop-physical"]
}
```

Open **Add tab > Device** in a session.
First use downloads the pinned device helpers from npm.
Android SDK tools and Node must already be installed. Both platforms stream H.264 through a shared viewer.
Android uses the device's encoder through scrcpy; iOS uses the simulator helper's native encoder.

## Use

Opening the panel only scans devices; it never boots or attaches one. Use the platform and
device pickers to choose between Android emulators, connected Android devices, and iOS
simulators, then press **Start** to open the selected device. Press **Stop** to release the
session's attachment without powering off the device. Refresh rescans without changing the
selection. Either platform's toolchain may be missing; the picker lists what the host can run.

Discovery and startup run in the background. The controls remain available while a device
boots; selecting another device cancels the pending attachment.

Each session controls its own device. Run iOS and Android side by side in separate sessions;
a device already controlled by another session cannot be attached. Tabs and windows showing
the same session share its device and agent-access setting. Closing a viewer stops its video
without detaching the device, so agents can keep working. Use `device.close` to
release it; deleting or moving the session also releases it. A failed device switch keeps the
previous attachment.

Refresh retries failed video capture without changing the attached device. If a helper exits,
the plugin restarts capture on the next stream request.

Agent access starts enabled. Use the switch to revoke access for the current
session. Agents can only use a device you have opened.
Installing an app or shutting down a device requires a separate permission prompt.

Cancelling a dispatched action cannot undo device input already sent. Read device state before
retrying an action whose outcome is unknown.

Tools use `device_*` names, or `device.*` in Code Mode. They can inspect the
screen, launch apps, enter text, interact with elements and take screenshots.

The first iOS automation command builds the agent's XCTest runner, which can take a few minutes.
Android devices connected over USB (or adb over TCP) appear beside emulators and stream through
the same viewer. Remote servers and direct keyboard input into the panel are still coming.

Prebuilt plugin files are included.

[Release notes for v0.4.0](https://github.com/viralcodex/opencode-demul/releases/tag/v0.4.0).

## Development

Use Bun 1.3.6 and a supported Node version to build and test it.

```sh
bun install --frozen-lockfile
bun run check
bun run bundle
bun run verify:package
```

MIT license.
Dependency licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
