## Overview

The Nozzle module contains two sub-pages: **Nozzles** and **Nozzle Tips**. Nozzle count and axis bindings are defined directly in the persistent configuration file and normally should not be changed manually.

<img width="803" height="773" alt="Nozzle configuration" src="https://github.com/user-attachments/assets/1a83d964-f2b5-4ad2-80b9-db4e6588c4b5" />

## Nozzle Configuration

For each nozzle, configure bindings for the vacuum-valve actuator, vacuum-sensor actuator, and blow-off actuator. These bindings are mainly intended for self-built hardware. Official MXPNP hardware is preconfigured and normally requires no changes.

The configuration also controls whether Tip changes are performed manually or automatically, and whether manual Tip runout calibration is available. Do not change these hardware-level settings unless you understand the connected controller and peripherals.

<img width="480" height="405" alt="Nozzle Tip change configuration" src="https://github.com/user-attachments/assets/a3cf1d15-c3bb-45df-9035-2c65c22b8876" />

## Tip Changes

Depending on the active configuration, Tip changes can be performed manually or automatically. Automatic Tip changes require a configured Tip Bank and a valid motion sequence for the installed hardware.

<img width="530" height="524" alt="Precision offset calibration" src="https://github.com/user-attachments/assets/2f167dec-6a70-4bfe-9049-3665a64a5e24" />

## Precision Offset Calibration

Precision Offset Calibration is a frequently useful function. Prepare a circular calibration object, then allow the nozzle to repeatedly pick up and place the object. MXPNP averages the measured offsets over multiple cycles and applies a correction to improve placement accuracy.

The user interface contains the execution steps for this calibration. Refer to the on-screen guidance when running it.

<img width="783" height="442" alt="Nozzle Tip configuration" src="https://github.com/user-attachments/assets/790b4820-763f-422a-aa17-d8b862fdd82f" />

## Nozzle Tip Configuration

Use the Nozzle Tip page to assign a clear name to each Tip. For Tip Runout Calibration, the Tip diameter must also be entered.

<img width="489" height="739" alt="Automatic Tip change location setup" src="https://github.com/user-attachments/assets/978ae32e-84d6-4d44-be2e-91526da07604" />

## Automatic Tip Change Positioning

On the hardware designed by the MXPNP author, automatic Tip changes are performed through a specific motion sequence. The sequence must be based on a known starting position.

The design includes a fixture visible to the camera. The relationship between its observed point and the Tip Bank origin can be configured, allowing visual recognition to find the starting position automatically. This substantially reduces the difficulty of programming the motion sequence. Refer to the related configuration documentation for further details.