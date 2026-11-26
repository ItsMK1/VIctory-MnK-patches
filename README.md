# VIctory MnK

Mouse and keyboard controls for VIctory on Windows. The patch maps your keyboard and mouse to the game’s controller input. You can turn the camera continuously in a window, aim with right-click, and change keys or sensitivity in `bindings.ini`. Both Series S and Series X presets use the same profile.

## Download

Download and extract the [v1.0.0 patch bundle](https://github.com/ItsMK1/VIctory-MnK-patches/archive/refs/tags/v1.0.0.zip). Choose **one** patch for the VIctory source you build.

| Your source tree | Patch |
| --- | --- |
| [CRAZECRAZE/VIctory at f5bce0b](https://github.com/CRAZECRAZE/VIctory/commit/f5bce0b67a0cc9acd466b927d858a1858282524e) on `raw-write-marks` | [raw-write-marks.patch](raw-write-marks.patch) |
| Original `cool_fox` source used for the Series S/X mouse and keyboard build | [cool-fox.patch](cool-fox.patch) |

## Install

You’ll need Git for Windows, the VIctory source, and the Rust and Visual Studio build tools required by your fork.

1. Open PowerShell in the root of **your VIctory source checkout**.
2. Set `$patch` to the extracted patch file. The following commands check compatibility before applying it.

   ```powershell
   $patch = 'C:\Downloads\VIctory-MnK\raw-write-marks.patch'
   git apply --check "$patch"
   if ($LASTEXITCODE -eq 0) { git apply "$patch" }
   ```

3. Rebuild. On the listed CRAZECRAZE revision, run `.\Setup.cmd` from the patched checkout to build and install. On the original `cool_fox` source, run `cargo build --locked --release -p victory` and point your launcher at the newly built executable. If the patch check failed, check the selected patch and revision before rebuilding.
4. From the patched source root, enable the profile for this PowerShell session. Then run your usual launcher **from the same window**, with your usual flags.

   ```powershell
   $env:VICTORY_MNK_BINDINGS = (Resolve-Path .\bindings.ini).Path
   ```

For a permanent setup with a batch launcher, copy `bindings.ini` next to your `.cmd` file and add this line before the game starts.

```bat
set "VICTORY_MNK_BINDINGS=%~dp0bindings.ini"
```

## Controls

| Input | Default action or controller output |
| --- | --- |
| Mouse movement | Camera / right stick |
| W, A, S, D | Move / left stick. A and D also steer |
| Left mouse | Shoot on foot, accelerate in a vehicle (RT) |
| Right mouse | Aim on foot, brake or reverse in a vehicle (LT) |
| F | Enter or exit a vehicle (Y) |
| Shift or Enter | Confirm or skip (A) |
| R or Backspace / Space | B / X |
| Tab / Q | Left / right bumper |
| Ctrl / middle mouse | Left / right stick click |
| Esc / V | Menu / View |
| Arrow keys | D-pad |

The game assigns actions to controller buttons in each context. Edit the active `bindings.ini` and restart VIctory to change bindings or `Sensitivity`. A valid profile takes priority over connected controllers. To return to standard input, remove the launcher line or run `Remove-Item Env:VICTORY_MNK_BINDINGS -ErrorAction SilentlyContinue` before restarting.

## Verification

Both patches applied to clean source trees on Windows. The GameInput tests passed on the pinned CRAZECRAZE revision (14 tests) and the original `cool_fox` source (10 tests). Mouse look was playtested on the original build. The CRAZECRAZE port still needs in-game verification.

To check your build, focus the game window and sweep the mouse repeatedly in one direction. The camera should keep turning. Alt-Tab and check the desktop cursor moves freely. Back in game, test F near a vehicle and both mouse buttons on foot and while driving.

## Credits and license

This project packages the input changes for VIctory. The CRAZECRAZE variant also handles that fork’s DualSense input path. Distributed under the [GNU GPL v3](LICENSE).