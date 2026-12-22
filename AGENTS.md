# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers features, the byte layouts, platform
setup (udev rules, macOS permissions, display scaling) and downloads; this file covers how the code fits together
and the rules that keep it working.

## What this is

Controller Explorer, a small Avalonia 11 desktop app (C#, .NET 10, CommunityToolkit.Mvvm) that lists connected game
controllers and shows their raw input report bytes live, highlighting the ones that change. It reads HID devices
on every platform through HidSharp, and on Windows also reads Xbox-style controllers through XInput
(Vortice.XInput).

## Commands

```bash
dotnet build ControllerExplorer.sln -warnaserror   # the app and its tests, net10.0; there is no global.json
dotnet test ControllerExplorer.sln                 # tests/ControllerExplorer.Tests (the desktop entry)
dotnet run                                         # run it from the repo root
dotnet publish ControllerExplorer.csproj -c Release -r win-x64 --self-contained -p:PublishSingleFile=true \
  -p:IncludeNativeLibrariesForSelfExtract=true -p:IncludeAllContentForSelfExtract=true
```

- The only tests are for the desktop entry; the reading code has none yet.
- Command-line: `--version` (or `-v`) prints `ControllerExplorer <version>` and exits; `install-desktop` and
  `uninstall-desktop` add or remove the Linux launcher entry. Anything else opens the window. Ctrl+S in the window
  saves a screenshot as PNG.
- On Linux, `AVALONIA_GLOBAL_SCALE_FACTOR` or `AVALONIA_SCREEN_SCALE_FACTORS` override the detected display scale.

## Layout

The project sits at the repository root.

- `Program.cs`: handles `--version` and the desktop-entry commands, applies `Platform.LinuxDisplayScaling` before
  Avalonia starts, then runs the app.
- `Desktop/DesktopEntry.cs`: the Linux `.desktop` file and icon `install-desktop` writes (no Avalonia in it; the
  test project compiles it in directly). `tests/` is excluded from the app's own compile.
- `Services/`: `IControllerService` (list devices, start and stop reading, `OnDataReceived`, `OnError`).
  - `HidControllerService.cs`: HidSharp; reads reports on a background task.
  - `XInputControllerService.cs`: Windows only, inside `#if WINDOWS`; polls XInput on a background task.
  - `CompositeControllerService.cs`: merges the two and routes reading to the right one.
- `Models/`: `ControllerDevice` (wraps a HID or XInput device) and `ControllerData` (one report's bytes).
- `ViewModels/`: `MainWindowViewModel` (device list, selection, a 200 ms timer that fades change highlights),
  `ControllerViewModel`, `ByteDisplayViewModel`.
- `Views/MainWindow.axaml`: the single window. `Converters/BoolToColorConverter.cs`: the status light.
- `Platform/LinuxDisplayScaling.cs`: works out the desktop scale (Hyprland, `GDK_SCALE`, `Xft.dpi`) for XWayland.
- `Assets/`: the README screenshots and the icon.

## Rules that keep it working

- **XInput stays Windows-only.** The csproj sets `TargetsWindows` from the runtime identifier (or, without one,
  from the building machine), defines `WINDOWS`, and only then references `Vortice.XInput`. Keep all XInput code
  inside `#if WINDOWS` so Linux and macOS builds stay clean, and so a `-r win-*` publish from Linux keeps XInput.
- **Device data arrives off the UI thread.** The services raise their events from background tasks;
  `MainWindowViewModel` posts them to `Dispatcher.UIThread`. Do the same for any new event.
- **Scaling runs first.** `LinuxDisplayScaling.Apply()` must run before any Avalonia code, and an explicit
  scale variable always wins over detection.
- **The icon** is drawn in `Assets/AppIcon.svg` (and `AppIcon-small.svg`, on a pixel grid for 16 to 24 px).
  `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and every window's
  `Icon`), `AppIcon.png` (embedded, for `install-desktop`) and `AppIcon.icns`; commit what it writes. A new window
  needs `Icon="/Assets/AppIcon.ico"`. On macOS the build (`build.yml`, on a `macos-15` runner; the rest on Linux)
  puts the program in `ControllerExplorer.app` with `AppIcon.icns` and `packaging/macos/Info.plist`, then seals it
  with an ad hoc `codesign`. The desktop entry's `StartupWMClass` must stay the assembly name, `ControllerExplorer`.
- **One self-extracting file.** Publish with `PublishSingleFile`, `IncludeNativeLibrariesForSelfExtract` and
  `IncludeAllContentForSelfExtract` (keep the last though the SDK warns about it). CI checks with
  `tools/check_single_file.py` that Skia and HarfBuzz are packed inside.
- **Reading must stop cleanly.** Services implement `IDisposable`; stop reading before switching devices or
  closing.

## Making a change

- Build with no new warnings and try the change with a real controller, since the reading code has no automated tests.
- If the window changes, update the screenshots in `Assets/` and the README.
- Update the README's byte-layout tables if the decoding changes.

## CI and releases

`.github/workflows/build.yml` runs on every push: build with warnings as errors and test, then publish a
self-contained single file for win-x64/x86/arm64, linux-x64/arm64 (on Linux) and osx-x64/arm64 (on `macos-15`, as
a signed-ad-hoc `.app`). Pushes to `main` refresh the rolling `latest` pre-release; a `v*` tag makes a release,
whose notes start with `packaging/release-install.md` (keep it in step with the README's Download section), with
`SHA256SUMS`. The version lives only in `<Version>` in `ControllerExplorer.csproj`; a tag must match it.
