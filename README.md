# AdventureEV

AdventureEV is a personal, experimental driver-assistance fork for **first-generation Rivian R1T and R1S vehicles using a comma four and the standard comma Rivian harness**. It takes [EVPilot's torque-only build](https://github.com/evpilotgo/openpilot/releases/tag/torque-2026.12.16-3415e93) and adopts [AdventurePilot's Rivian steering torque limits](https://github.com/AdventurePilotDev/AdventurePilot/blob/5017e16ffd08663d20b4a3b3fcb128cae9ccee54/opendbc_repo/opendbc/car/rivian/values.py#L127-L136). The point is to give the existing steering controller more authority when the original torque limit is reached, without requiring the hardware used by EVPilot's angle-steering builds.

**This is not self-driving or a recommended first install.** If you've never used a comma, start with [official openpilot](https://comma.ai/openpilot) on a [supported vehicle](https://comma.ai/vehicles). AdventureEV raises a steering limit in the hardware's safety firmware; see [the upstream guidance and why we keep logs local](#why-adventureev-keeps-logs-local). Passing software tests is not proof of safe steering on the road. Keep your hands on the wheel, eyes on the road, and be ready to take over immediately.

## Key features

- **More available steering torque (from AdventurePilot):** AdventureEV adopts higher speed-dependent limits in both the Rivian steering controller and panda's safety firmware. See [what changed](#what-changed) for the exact limits.
- **Steering with the standard Rivian harness (from EVPilot):** The controller requests turning force from the truck's power steering rather than a specific steering-wheel angle. It does not require the xnor Extreme kit.
- **Steering assistance separate from cruise (from EVPilot and sunnypilot):** Enhanced MADS lets you use steering assistance independently of cruise. With optional experimental speed control off, Rivian's own adaptive cruise still handles speed and following distance.
- **Selectable lane-centering options (from EVPilot):** Choose **Off**, **Blendful**, or **Lane Guard** under **Steering**.
- **Local-only drive logs (AdventureEV change):** Drive and diagnostic logs are still recorded on the comma, but the [built-in upload paths are disabled](#why-adventureev-keeps-logs-local).

## Where it comes from

A **comma four** is a windshield-mounted device with cameras and a computer. A **harness** is the vehicle-specific wiring that lets it communicate with the truck. **openpilot** is the software that runs on the device. A **fork** is a separately maintained version of that software, not an app you install alongside it.

| Project | What AdventureEV uses |
| --- | --- |
| [comma.ai openpilot](https://github.com/commaai/openpilot) | The original driving stack: camera-based driving models, steering and cruise-control software, driver monitoring, and the on-device interface. |
| [sunnypilot](https://github.com/sunnypilot/sunnypilot) | The openpilot fork underneath EVPilot, with features such as the driving-model picker and MADS, which can let you use steering assistance separately from cruise. |
| [EVPilot](https://evpilotgo.com/) | The complete starting point is its [`torque` branch at `3415e93c`](https://github.com/evpilotgo/openpilot/commit/3415e93c4076b3053f737174de8b6a44c75971e5). This brings in EVPilot's Rivian integration, built in part on xnor-tech's Rivian port, and its Rivian-specific steering and cruise behavior. |
| [AdventurePilot](https://github.com/AdventurePilotDev/AdventurePilot) | The speed-dependent Rivian steering torque limits for the controller and the safety firmware. No other AdventurePilot features are imported. |

AdventureEV does not add angle steering or change cruise-control logic, driving models, or driver monitoring from its EVPilot base. This guide does not cover experimental speed control, aftermarket harnesses, other comma models, or Gen 2 Rivians.

## What changed

- The [Rivian controller](opendbc_repo/opendbc/car/rivian/values.py) can request more steering torque at a given speed. These are caps in the controller's own units, not newton-metres and not the force the truck will always apply.
- The [Rivian safety firmware](opendbc_repo/opendbc/safety/modes/rivian.h) that runs on the device's vehicle-communications board (called **panda**) checks steering requests before they reach the truck. Its cap was raised to cover the new controller range. The steering rate limits were not changed.
- A [regression test](opendbc_repo/opendbc/safety/tests/test_rivian.py) checks that the firmware accepts the controller's maximum request in both directions across a range of simulated speeds. The full [safety suite](opendbc_repo/opendbc/safety/tests/test.sh) passed on the [published software revision `aa913820`](https://github.com/jschert/AdventureEV/commit/aa913820ae30e7688b1fae1d1b1d48c2c77a4417), with 100% line and branch coverage under the suite's rules. That does not validate handling, stability, or recovery in a real vehicle.

| Speed (approx.) | EVPilot controller cap | AdventureEV controller cap |
| --- | ---: | ---: |
| 20 mph or less | 350 | 385 |
| 29 mph | 300 | 350 |
| 38 mph | 250 | 332 |
| 56 mph | 250 | 295 |
| 60 mph or more | 250 | 275 |

The speeds shown are rounded; the software interpolates the limits between its speed breakpoints. See the [complete comparison with EVPilot](https://github.com/jschert/AdventureEV/compare/3415e93c4076b3053f737174de8b6a44c75971e5...AdventureEV) for the exact changes. This fork does not automatically pull new code from its upstream projects.

## Why AdventureEV keeps logs local

The [community-maintained openpilot fork guide](https://github.com/commaai/openpilot/wiki/Forks#badunsafe-forks) lists changes to panda's steering-limit values among features that “do not meet comma safety guidelines.” Its warning is: “The features may get you banned if your device logs are uploaded to the comma server.”

AdventureEV raises those limits on Rivian. In response to the guide's warning, we chose to disable the built-in log uploads. That choice does not change the steering limits.

AdventureEV still records drive and diagnostic logs locally. It disables the built-in uploaders, remote requests for recorded logs or clips, and forwarding of saved diagnostics and stats. Existing upload settings cannot override this, and reconnecting does not resume saved upload requests. Setup, updates, and other online features can still use the network. This change cannot remove data already uploaded by a previous build.

## Install on a comma four

1. Confirm you have a **Gen 1 R1T or R1S** and the **vehicle-specific standard comma harness**. Follow [comma's hardware setup guide](https://comma.ai/setup) for the mount, wiring, and power. If you already use a different build, save any logs or settings you need first: uninstalling can remove local data and settings.
2. With the vehicle **parked** and the device on reliable power and Wi-Fi, go to **Settings → Software → Uninstall openpilot** if software is already installed. Wait for the setup screen. On a new device, start from that screen.
3. Choose **Custom Software** and enter **`jschert/AdventureEV`** exactly. No GitHub account or computer is needed. This is comma's `account/branch` shorthand; the old `jschert/openpilot` GitHub address redirects to this repository.
4. Let installation and the first startup finish while parked. Startup can take longer while the device builds the software. Follow any on-screen setup and calibration prompts. If there's a fault, calibration won't finish, or steering feels wrong, stop using the assistance and return to official software.

**Return to official openpilot:** While parked, uninstall AdventureEV from **Settings → Software** and enter **`openpilot.comma.ai`** on the **Custom Software** screen. If you cannot reach Settings, use [comma's device support guide](https://comma.ai/support/comma-four-common-issues) for recovery. Other builds have their own upload behavior.

## License and affiliation

This is an independent project, not affiliated with or endorsed by comma.ai, sunnypilot, EVPilot, AdventurePilot, xnor-tech, or Rivian. It comes with no warranty. You are responsible for complying with local laws and regulations.

This project uses software from Haibin Wen and SUNNYPILOT LLC and is licensed under a custom license requiring permission for use. See [LICENSE.md](LICENSE.md) for the custom terms and [LICENSE](LICENSE) for the original openpilot MIT license.

<details>
<summary>Original openpilot notice</summary>

> openpilot is released under the MIT license. Some parts of the software are released under other licenses as specified.
>
> Any user of this software shall indemnify and hold harmless Comma.ai, Inc. and its directors, officers, employees, agents, stockholders, affiliates, subcontractors and customers from and against all allegations, claims, actions, suits, demands, damages, liabilities, obligations, losses, settlements, judgments, costs and expenses (including without limitation attorneys’ fees and costs) which arise out of, relate to or result from any use of this software by user.
>
> **THIS IS ALPHA QUALITY SOFTWARE FOR RESEARCH PURPOSES ONLY. THIS IS NOT A PRODUCT.
> YOU ARE RESPONSIBLE FOR COMPLYING WITH LOCAL LAWS AND REGULATIONS.
> NO WARRANTY EXPRESSED OR IMPLIED.**

</details>
