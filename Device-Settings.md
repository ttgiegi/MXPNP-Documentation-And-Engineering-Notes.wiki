## Overview

The Device Settings page uses a tiered menu. The **Basic**, **Advanced**, and **Engineer** levels expose progressively more complex settings. For official MXPNP designs, the author's presets are normally sufficient, so most settings do not require adjustment. This page documents the configuration options that are used most often.

<img width="836" height="725" alt="Device basic settings" src="https://github.com/user-attachments/assets/6c925bc6-0fc3-4929-afaf-78c7184fa248" />

## Device Basics and Automatic Actions

At the **Advanced** filter level, Device Basics provides switches for automatic machine behavior:

- Automatically run **Home** after connecting.
- Automatically move to the configured **Park** position after homing.
- Automatically return the currently loaded Nozzle Tip to its matching Tip Bank position after the placement workflow ends.

Automatic Nozzle Tip return requires a configured Tip Bank and enabled automatic nozzle-change behavior.

<img width="775" height="540" alt="Visual Homing settings" src="https://github.com/user-attachments/assets/39427da0-f184-45d4-a536-8b46504f1fb2" />

## Visual Homing

At the **Advanced** filter level under Motion Parameters, the Vision and Motion module provides **Visual Homing** settings. Visual Homing uses a fixed circular target on the machine together with computer vision. After each normal Home operation, it measures the target position, compares it with the configured reference position, and corrects coordinate-system offset. This improves repeatability.

Official MXPNP hardware includes this target. For a self-designed machine, decide whether to enable Visual Homing and how to provide the target based on the needs of the machine.

<img width="761" height="413" alt="Location and parking settings" src="https://github.com/user-attachments/assets/11cd47b9-28f1-4ed5-843a-c478d2470835" />

## Locations and Parking

Location and parking settings define the machine's **Park Location** and the discard location. Adjust these positions as required by the physical machine and the intended workflow.

<img width="795" height="452" alt="Axis configuration" src="https://github.com/user-attachments/assets/7e07b10e-3642-4364-bef0-874c9568116b" />

## Axis Configuration

Axis configuration is normally authored in the persistent configuration file. Editing the JSON configuration directly is not recommended unless you understand the machine's motion system and the exact consequence of the change.

<img width="822" height="454" alt="Actuator configuration" src="https://github.com/user-attachments/assets/721ad0ca-a506-478b-aa33-4a37bef6ce9d" />

## Actuator Configuration

Actuator settings allow commands for individual peripherals to be adapted to the actual firmware and connected hardware. Do not modify them unless you understand the controller commands and the intended peripheral behavior. The default templates target the MXPNP official motion-controller implementation.

<img width="778" height="414" alt="Motion controller communication settings" src="https://github.com/user-attachments/assets/18541b03-2b64-4a9c-ade0-2d9f5def2030" />

## Motion Controller Communication

The communication setting only selects which existing communication resource the motion controller will use. Configure the resource first in **Communication Configuration**, then choose it here. This field must reference a configured resource and must not be filled with arbitrary connection details.