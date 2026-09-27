# Basic Machine Operation

This guide covers basic operation after the machine has been configured and is ready to move. Clear the working area before commanding motion, keep the emergency stop accessible, and do not use manual motion when the machine state is not understood.

## 1. Connect the machine

Click **Connect**, the first button at the upper left of the main window. MXPNP then attempts to connect to the configured hardware.

- While connecting, the button pulses amber.
- When the connection succeeds, the button becomes green and changes to the disconnect action.
- A red button indicates a connection fault; correct the hardware issue before retrying.

<img width="856" height="744" alt="Connection button states before the machine is connected" src="https://github.com/user-attachments/assets/ba654dca-b5ab-4435-b9ea-f6cd57333a87" />

After a successful connection, the manual-control area at the lower left of the main window opens automatically.

<img width="900" alt="Connected MXPNP main window with the expanded manual-control area" src="https://github.com/user-attachments/assets/bed8112f-51d2-4f54-b7cc-6d906ae0a0bf" />

## 2. Check the cameras and lights

Use the camera controls above the preview area to select the Mark camera or a parts camera, then use the corresponding light control to inspect the live image. Camera and light controls are available only when the required hardware is connected and the camera is not occupied by another operation.

<img width="595" height="60" alt="Camera preview and light controls" src="https://github.com/user-attachments/assets/3fd9044a-04d9-44ab-adb2-a6e458684724" />

## 3. Home before manual motion

The manual-control area provides the controls used throughout the following steps.

<img width="550" height="394" alt="MXPNP manual-control area" src="https://github.com/user-attachments/assets/776f2b69-682f-4c6d-8903-5687b30a3d2b" />

Before jogging the machine, press the **Home** button in the manual-control area. The Home icon pulses amber while the operation is running. When it completes, the button turns green; a red state indicates that Home failed.

Manual movement commands are available only after the machine is connected, Home has completed, and the machine is in an allowed manual or idle state.

## 4. Select the device to operate

The Mark camera and numbered nozzle buttons at the upper right of the manual-control area select the current target device. The selected target determines where supported motion commands apply.

A camera can be selected for camera-related operation and, where it is mounted to a movable head, X/Y movement. Z movement, rotation, Discard, and vacuum controls apply only when a nozzle is selected.

## 5. Use manual movement

Choose a step distance before using the direction buttons. Each press moves the selected device by that distance. For example, selecting **1** moves X/Y or Z by 1 mm; the same selection moves a nozzle rotation axis by 1 degree. Start with a small step and confirm the machine response before using a larger value.

- The X/Y arrow buttons jog the selected device in the indicated direction.
- The **P** button in the X/Y group parks the selected device's head at its configured X/Y parking location. The head is raised to its configured safe Z height before this movement.
- The Z up arrow parks the selected nozzle's Z axis at its configured retract/home coordinate. Z down is available only for a selected nozzle.
- The center button in the rotation group parks the selected nozzle's rotation at 0 degrees in the software's current coordinate system. This is not a physical absolute-angle reference.

## 6. Set the global speed

The speed slider controls the global speed multiplier for manual movement and other machine motion. It ranges from 5 to 100 percent. Use a lower setting while checking a new machine setup or working near fixtures.

## 7. Use nozzle-specific controls

With a nozzle selected:

- The trash-can button runs **Discard** for that nozzle.
- The vacuum button toggles that nozzle's vacuum control.

These controls are unavailable when a camera is selected.

## Basic operating sequence

1. Connect the machine.
2. Check the live camera image and lighting.
3. Home the machine and wait for the green Home state.
4. Select the camera or nozzle to operate.
5. Start with a small step distance and low global speed.
6. Use the jog, park, retract, rotation, Discard, or vacuum controls as needed.

These controls are intended for basic inspection and manual operation. Use the emergency stop if the machine moves unexpectedly.