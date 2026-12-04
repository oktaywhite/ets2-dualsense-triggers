<div align="center">

<img src="docs/preview.png" alt="ETS 2 DualSense Heavy Feel" width="100%">

<br><br>

**Native Euro Truck Simulator 2 plugin for PS5 DualSense controllers (Bluetooth & USB).**

Heavy truck adaptive triggers, 1:1 gyro steering, engine/road rumble, status LEDs, and a live in-game overlay (`INSERT`).

<br>

| Download | Description |
| :--- | :--- |
| **[`ETS2_DualSense_Setup.exe`](release/ETS2_DualSense_Setup.exe)** | **Main Installer** — Auto-detects ETS 2, installs plugin, checks ViGEmBus, includes Uninstall |
| [`heavy_throttle_physics.scs`](release/heavy_throttle_physics.scs) | Optional physics mod — heavier diesel flywheel inertia & cab mass (`1050 kg`) |
| [`optional/controls.sii`](optional/controls.sii) | Optional gamepad config — non-linear diesel throttle curve (`pow 1.75`) |

<br>

<sub>Windows 10 / 11 (x64) · Bluetooth & USB · Works with Steam Input · No VC++ / .NET / DS4Windows / DSX required · Never touches your `controls.sii`</sub>

</div>

<br><br>

<img src="docs/sec_features.png" alt="01 Features" width="100%">

<br><br>

- **Adaptive Triggers (R2 / L2):** Progressive heavy truck throttle resistance scaled by cargo mass and hills, plus air-brake resistance scaled by brake air pressure. Trigger vibration is off by default.

- **1:1 Gyro Steering Wheel:** Reads DualSense 6-axis IMU over Bluetooth or USB via ViGEmBus, with closed-loop 1:1 wheel angle lock (works alongside Steam Input), 2-second calibration, and live DualSense button binding.

- **Touchpad Cabin Look:** Swipe the DualSense touchpad to look around the truck cabin just like a mouse (right analog stick continues working as backup). Double-tap the touchpad to snap the camera back to center (`1` key).

- **Driving Rumble & Independent Events:** Engine strain, diesel idle, engine brake/retarder, gear shift thump, cab jolts — plus independent starter cranking, left/right corner body roll warning, refueling pulse, and 5s fine siren rumble.

<br>

### DualSense LED Reference

| Indicator | What it shows |
| :--- | :--- |
| **Touchpad Lightbar** | Continuous fuel level (`100%` green → yellow → orange → `0%` red) · **Green** blink on turn signals · **Red** blink on hazards · **Red** on parking brake · **Blue** on retarder · **Red / Blue** flash on traffic fines (5s) |
| **5 White Player LEDs** | Parking lights (`○ ○ ● ○ ○`) · Low beam (`● ○ ○ ○ ●`) · High beam (`● ● ● ● ●`) |
| **Mic Orange LED** | Solid orange on minor wear/warnings · Pulsing orange on critical warnings or high damage |

<br>

### 1:1 Gyro Steering Presets

| Preset | Max Angle | Deadzone | Curve | Smoothing | Feel |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Agile** | `35°` | `1°` | `1.10` | `12%` | Quick city maneuvers with small wrist tilts |
| **Realistic** *(Default)* | `45°` | `1°` | `1.45` | `18%` | Balanced 1:1 truck wheel feel for highway & city |
| **Heavy** | `75°` | `2°` | `1.65` | `30%` | Wide wheel rotation and extra highway stability |

<br><br>

<img src="docs/sec_install.png" alt="02 Download & Install" width="100%">

<br><br>

> [!IMPORTANT]
> **Steam Input & Gyro Steering Setup (Read This First!)**
>
> - **Recommended (Zero-Config Plug & Play):** Right-click **Euro Truck Simulator 2** in Steam → **Properties → Controller** → set the override dropdown to **Enable Steam Input** *(not "Use default settings")*. This forces Steam to merge your DualSense and our virtual ViGEmBus gyro controller (`steam.fusion`), so gyro steering works automatically even when ETS 2 Controls shows **Keyboard only**.
>
> - **If `XInput Gamepad 1` / `Xbox 360 Controller for Windows` shows up in ETS 2 Controls:** This happens when ETS 2 is set to **Use default settings** (with Xbox Steam Input off) or **Disable Steam Input**. Either switch ETS 2's Controller override to **Enable Steam Input** (recommended above), **or** select `XInput Gamepad 1` / `Xbox 360 Controller for Windows` in the `+ None` dropdown under **ETS 2 → Options → Controls** and assign **Steering Axis** (use the **ETS 2 Axis Binding Helper (3s)** button in the Gyro tab). *(If you set Controller Subtype to **Steering Wheel**, turn **1:1 wheel angle lock** OFF; if left as **Gamepad**, keep it ON.)*
>
> - **Missing Buttons / Keybinds After Switching Input?** If your controller buttons stop responding or disappear after enabling Steam Input / selecting Xbox input, you can rebind every button directly in Steam: open **Steam Overlay (`Shift + Tab`) → Controller Settings → Edit Layout** (or **Steam Library → ETS 2 → Controller icon → Edit Layout**), pick the **Driving** / **Menu** tab at the top, and assign any missing actions there.

<br>

### 1. DualSense Plugin *(Recommended)*

1. Download **[`ETS2_DualSense_Setup.exe`](release/ETS2_DualSense_Setup.exe)** and run it.

2. Check the live system scan (Windows x64, DualSense, ViGEmBus, ETS 2 path).

3. Press **`[1]`** to install. Your existing settings (`ets2_dualsense_feel.ini`) are preserved on updates.
   - *ViGEmBus is only needed if you use the **Gyro Steering** tab — Setup downloads and installs it automatically (no `winget` or manual steps required).*

4. Launch ETS 2 and click **OK** on the SCS SDK prompt.

> To remove the plugin anytime, run `ETS2_DualSense_Setup.exe` and press **`[3]` Uninstall**.

<br>

### 2. Heavy Physics Mod *(Optional)*

Copy [`heavy_throttle_physics.scs`](release/heavy_throttle_physics.scs) into `Documents\Euro Truck Simulator 2\mod\` and enable it in the in-game **Mod Manager**.

<br>

### 3. Gamepad Config *(Optional)*

Back up your existing `controls.sii` first, then copy [`optional/controls.sii`](optional/controls.sii) into `Documents\Euro Truck Simulator 2\steam_profiles\<your_profile_id>\`.

<br><br>

<img src="docs/sec_overlay.png" alt="03 In-Game Overlay & Controls" width="100%">

<br><br>

- **Toggle Overlay:** Press **`INSERT`** anytime in-game (or click the tray icon) to switch between **Driving**, **Extras**, **Gyro**, and **Touchpad** tabs and toggle **EN / TR**.

- **Touchpad Cabin Look:** Enable it in **`INSERT` → Touchpad** to turn the driver's head smoothly by swiping the DualSense touchpad (like a mouse). Only active while driving in ETS 2; your right analog stick keeps working as backup. Double-tap the touchpad to recenter the cabin view.

- **Fullscreen Tip:** If the overlay does not appear over exclusive fullscreen, set ETS 2 Display Mode to **Borderless Fullscreen**.

- **Gyro First-Time Setup:** Make sure **Steam Input** is enabled for ETS 2, then open **`INSERT` → Gyro**, enable **Gyro Steering**, hold the controller level for 2 seconds, and click **Calibrate (2s)**.
  - *Tip:* If steering feels sluggish at highway speeds, set ETS 2 **Steering Sensitivity** to `0.85–1.00` and **Highway speed smoothing** to `0%`.

- **Standalone Menu:** Run `ets2_dualsense_helper.exe --menu` from `<ETS2>\bin\win_x64\plugins\` to tweak settings without launching ETS 2.

- **Automatic Update Check:** On every ETS 2 launch, the plugin silently checks GitHub for newer releases and asks if you want to download and launch the latest `ETS2_DualSense_Setup.exe` (your saved settings are preserved).

- **Log File:** `%TEMP%\ets2_dualsense_feel.log`.

<br>

---

<div align="center">
<sub>Copyright © 2026 oktaywhite · All Rights Reserved — See <a href="LICENSE">LICENSE</a></sub>
</div>
