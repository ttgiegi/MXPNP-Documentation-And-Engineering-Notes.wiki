<img width="960" height="516" alt="Calibration Center" src="https://github.com/user-attachments/assets/08e38b58-5b44-4b71-91c2-f0abb4193731" />

## Overview

Most of MXPNP's calibration functions are gathered in the Calibration Center. Each available item is a card, and the card itself explains how to perform that calibration. This page does not repeat those step-by-step instructions.

After a machine is assembled, a few calibrations are required before vision can be relied on. Those items are described below.

<img width="758" height="350" alt="Image orientation" src="https://github.com/user-attachments/assets/6fb22db0-6c29-4493-9787-5a318389d6f7" />

## Image orientation

Vision recognition depends on an image orientation that matches the machine's coordinate convention. If the orientation is wrong, visual compensation is applied in the wrong direction. This is a required baseline calibration.

<img width="755" height="520" alt="Work-plane UPP" src="https://github.com/user-attachments/assets/d5573b5c-c22c-48f9-9ef9-48da7489686e" />

## Work-plane UPP

Work-plane UPP is also required. It tells the system how to convert between pixel measurements and physical distance. Calibrate it for both the Mark camera and the Parts camera.

Two modes are supported:

- Capture a rectangular calibration object of a known size, then derive the scale from that recognition.
- Capture a checkerboard with a known grid spacing, then derive the scale from the grid.

The Parts camera also has a thickness compensation for the calibration object. Use it so the object's surface sits on the camera's focal plane during calibration. For the Mark camera, calibrate on the main working plane.

This calibration affects vision accuracy. A dedicated checkerboard is strongly recommended.

<img width="759" height="534" alt="Bottom camera work-plane Z" src="https://github.com/user-attachments/assets/aea4c800-a56b-4ffb-9dbe-d8517d47821f" />

## Bottom camera work-plane Z

This card runs a focal-plane search. The search estimates the sharpest working plane of the Parts camera and helps you set that plane. It is not required, but it is recommended.

Before you start, mount an object on the nozzle that the camera can photograph with clear detail. A search that uses only the bare nozzle often does not find the best sharpness.

<img width="748" height="607" alt="Settle and capture diagnostics" src="https://github.com/user-attachments/assets/0611f096-8065-4a9a-b4a7-a8146d7bf4ee" />

## Settle & Capture Diagnostics

This diagnostic evaluates how long to wait after motion, and which strategy should decide that the image is stable enough to capture. It affects the machine's capture cycle time and can be adjusted to suit the machine.

## Other functions

Other Calibration Center functions that are not described here are usually not required. Explore them if you are interested.

Checkerboard distortion calibration is one of those cases. A lens without obvious distortion usually does not need it. Consider it only when image distortion is clearly affecting recognition.

Confirm every calibration result and save it manually with **Save to Config**. The software does not save calibration data silently.

Some functions are experimental. They are not guaranteed to work completely, and exploring them on your own is not recommended.
