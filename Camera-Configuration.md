<img width="850" height="728" alt="Camera configuration overview" src="https://github.com/user-attachments/assets/b914f7b1-125c-4a8d-b47c-ec9f5640185a" />

## Overview

MXPNP is an SMT pick-and-place project assisted by computer vision. At the time of writing, its hardware design assumes one Mark camera and one Part camera. Multiple Part cameras can be configured, but the recognition workflow currently uses only one Part camera; multi-camera recognition is planned for a future release.

Only UVC cameras are currently supported. Support for other camera types is also a future feature.

Use this page to give each camera a clear, human-readable name and configure it according to the capabilities of the selected device. MXPNP presents the supported resolution and frame-rate combinations, together with the primary adjustable parameters: brightness, contrast, and exposure.

These cameras provide input for vision algorithms, so configure them to make the target as distinct as possible for the machine. Brightness and exposure settings that look comfortable to a human observer can make machine-vision results worse. Do not use visual comfort as the main criterion; prioritize clear and stable feature separation for the object being inspected.

When using cameras that are not supplied by MXPNP, request distinct device identity information from the manufacturer. For example, use different Friendly Names such as `Mark Camera` and `Part Camera`, as well as distinct VID/PID values. The exact text and identifiers are not important; what matters is that each physical camera has an unambiguous identity. MXPNP uses these identifiers to open the intended device, and identical cameras without distinct identity information may not always be differentiated correctly.

<img width="837" height="715" alt="Frame rate, light binding, and warm-up configuration" src="https://github.com/user-attachments/assets/b4cfae71-b02a-4821-8069-23e012162eda" />

## Frame Rate and Lighting

The available frame-rate settings shown by MXPNP come directly from the selected camera module. Two cameras previewing at 1 megapixel and 30 fps do not place significant pressure on a USB 2.0 connection, so 30 fps can be used confidently when the camera supports it.

Bind the illumination source to the actuator channel that matches the actual hardware wiring. The default light warm-up settings have been tested to work well with MXPNP official hardware. If you use a different hardware combination, test and tune these values yourself.

The light binding area includes a **Test Light** button. Once the equipment is online, use it to confirm that the configured actuator channel controls the intended physical light source.

<img width="817" height="617" alt="Part camera position configuration" src="https://github.com/user-attachments/assets/75b18926-329c-4707-a64a-78156cfaeb21" />

## Part Camera Position

A Part camera requires an additional absolute-position setting. Unlike the Mark camera, which is treated as the coordinate origin `(0, 0)`, the Part camera is fixed to the machine and must have its position defined explicitly. This position is also the reference point for later vision functions, so set it as accurately as practical.

MXPNP sets this position by reading coordinates from a nozzle. Use manual controls to move the selected nozzle so that its center aligns with the crosshair at the center of the camera image, then select **Read from Nozzle**. Before using this function, configure the Head Offset for the target nozzle.

## Saving Changes

All camera configuration changes must be saved explicitly. Select **Save to Configuration** after completing the setup; otherwise, the changes are intentionally discarded and will not be used in later connections.