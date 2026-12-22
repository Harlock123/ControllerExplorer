<!-- The start of every tagged release's notes (build.yml prepends it to GitHub's generated changelog). -->
## Install

One download per system, with everything inside (no .NET to install).

- **Windows** (`win-x64`, `win-arm64`, `win-x86`): unzip and run `ControllerExplorer.exe`. Xbox-style controllers are read through XInput, everything else through HID.
- **macOS** (`osx-arm64` for Apple silicon, `osx-x64` for Intel): untar and open `ControllerExplorer.app` (drag it to Applications if you like). It isn't signed with an Apple developer ID, so the first time macOS won't open it ("Apple could not verify Controller Explorer is free of malware"): choose **Done**, then open **System Settings › Privacy & Security**, scroll down to the note about Controller Explorer and click **Open Anyway** (and **Open Anyway** again, with your password). After that it opens like any other app. If macOS says instead that it "is damaged and can't be opened", it isn't: in Terminal, in the folder the app is in, clear the download mark once, then open it:
  ```bash
  xattr -dr com.apple.quarantine ControllerExplorer.app
  ```
  To read controllers it may also need adding under **System Settings › Privacy & Security › Input Monitoring**.
- **Linux** (`linux-x64`, `linux-arm64`): untar and run `./ControllerExplorer`. To put it in the app launcher with its icon, run `./ControllerExplorer install-desktop` once. Controllers are `/dev/hidraw*` devices, which need a udev rule before a normal user can read them: the README's *Platform Notes › Linux* section has it.

`SHA256SUMS` lists each download's checksum.
