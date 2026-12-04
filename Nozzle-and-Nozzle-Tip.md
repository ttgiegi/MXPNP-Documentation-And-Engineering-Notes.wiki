## Overview

The Nozzle module contains two sub-pages: **Nozzles** and **Nozzle Tips**. Nozzle count and axis bindings are defined directly in the persistent configuration file and normally should not be changed manually.

<img width="803" height="773" alt="Nozzle configuration" src="https://github.com/user-attachments/assets/1a83d964-f2b5-4ad2-80b9-db4e6588c4b5" />

## Nozzle Configuration

For each nozzle, configure bindings for the vacuum-valve actuator, vacuum-sensor actuator, and blow-off actuator. These bindings are mainly intended for self-built hardware. Official MXPNP hardware is preconfigured and normally requires no changes.

The configuration also controls whether Tip changes are performed manually or automatically, and whether manual Tip runout calibration is available. Do not change these hardware-level settings unless you understand the connected controller and peripherals.

<img width="480" height="405" alt="Nozzle Tip change configuration" src="https://github.com/user-attachments/assets/a3cf1d15-c3bb-45df-9035-2c65c22b8876" />

## Tip Changes

Depending on the active configuration, Tip changes can be performed manually or automatically. Automatic Tip changes require a configured Tip Bank and a valid motion sequence for the installed hardware.

<img width="482" height="201" alt="Precision Calibration" src="https://github.com/user-attachments/assets/1debe999-b5c2-4c71-a49f-a322b8e278f4" />

## Precision Calibration

Precision Calibration uses vision and a calibration target to measure the selected nozzle's Head Offset at relatively high accuracy. That offset is an important part of the final placement result, so it is worth calibrating automatically.

Place a thin circular target of known diameter in the Mark camera's field of view. The target needs to be loose enough for the nozzle to pick up. Enter **Target Z (Nozzle)** — this calibration height is usually a negative coordinate — and the measured **Target Diameter**, then select **Start Calibration**.

The machine finds the center of the target. It then repeatedly picks the target up, rotates it 180 degrees, puts it back down, and measures the center again. After several cycles it reports an offset correction. Review the result and save it yourself with **Apply & Save** to finish the calibration. The software does not save the result silently.

<img width="426" height="240" alt="Precision Calibration motion" src="https://github.com/user-attachments/assets/649d83c8-671e-4bf0-bef1-ebd15180cc84" />

<img width="783" height="442" alt="Nozzle Tip configuration" src="https://github.com/user-attachments/assets/790b4820-763f-422a-aa17-d8b862fdd82f" />

## Nozzle Tip Configuration

Use the Nozzle Tip page to assign a clear name to each Tip. For Tip Runout Calibration, the Tip diameter must also be entered.

<img width="489" height="739" alt="Automatic Tip change location setup" src="https://github.com/user-attachments/assets/978ae32e-84d6-4d44-be2e-91526da07604" />

## Automatic Tip Change Positioning

On the hardware designed by the MXPNP author, automatic Tip changes are performed through a specific motion sequence. The sequence must be based on a known starting position.

The design includes a fixture visible to the camera. The relationship between its observed point and the Tip Bank origin can be configured, allowing visual recognition to find the starting position automatically. This substantially reduces the difficulty of programming the motion sequence. Refer to the related configuration documentation for further details.