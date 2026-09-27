## Overview

MXPNP provides guided, workflow-based calibration features. Some are experimental or optional, so this page documents only the selected functions most relevant to a typical setup. Calibration results must always be saved explicitly; unsaved results are not persisted.

<img width="544" height="961" alt="Calibration Center overview" src="https://github.com/user-attachments/assets/6808796d-1e14-4526-9579-d1aeb8639274" />

## Traditional Camera Calibration

Traditional Camera Calibration primarily adapts a camera to its physical installation orientation. Use it to align the calibrated camera image with MXPNP's coordinate convention. Official MXPNP hardware does not normally require camera-orientation adjustment.

This calibration uses a chessboard target and the interface guides the process. Its purpose is to remove lens distortion. Official MXPNP hardware normally uses low-distortion lenses. Support for large-distortion and fisheye lenses is experimental because they are not part of the officially defined hardware combination; successful results are not guaranteed.

<img width="692" height="685" alt="Units-per-Pixel calibration" src="https://github.com/user-attachments/assets/4cde1c94-7821-4656-957e-c7d52e0483ea" />

## Units-per-Pixel Calibration

Units-per-Pixel (UPP) calibration connects the pixel coordinate system to the physical machine coordinate system. Its accuracy directly affects the accuracy of visual compensation.

MXPNP can estimate UPP automatically from a plain rectangular calibration object, such as a white ceramic tile. However, a chessboard target is strongly recommended because it provides a substantially higher detection success rate and more stable results.

Place the chessboard on the target working plane before starting. UPP depends on both camera position and capture position, so calibration must be performed at the real working plane. Enter the number of inner-corner rows and columns, along with the square spacing, then select **Start**. The system captures the image and calculates the result automatically.

## Optional and Experimental Calibration

White Balance Calibration is optional and requires a gray card. It is generally not recommended for normal setups.

Advanced Plane Calibration is currently experimental.

<img width="740" height="450" alt="Part camera focal-plane search" src="https://github.com/user-attachments/assets/0d6cb7d2-5120-45e5-a510-131da813084d" />

## Part Camera Focal-Plane Search

Camera Focal-Plane Search automatically identifies the best imaging plane for the Part camera. Using the resulting position as the Part camera's working position is the currently recommended approach.

## Automated Diagnostics

Backlash Calibration uses a fixed visual target on the machine to test backlash automatically and recommends whether the result should be applied. Because the workflow is largely automated, no detailed manual procedure is included here.

X/Y Motion Capability Diagnostics are intended to explore the practical limits of the mechanical system and motion controller. Typical users do not need to use this feature.

Stable Acquisition Diagnostics compares camera frames after motion and automatically suggests an appropriate stability-detection strategy. This is also a mostly automated function.

<img width="712" height="529" alt="Calibration guidance and result saving" src="https://github.com/user-attachments/assets/318b133b-c1d8-44c2-b562-a2d25abace1b" />

## Save Results and In-App Guidance

Save every completed calibration result explicitly; otherwise, it will not be persisted. The bottom section of the Calibration Center also provides calibration guidance that can be viewed directly inside MXPNP.