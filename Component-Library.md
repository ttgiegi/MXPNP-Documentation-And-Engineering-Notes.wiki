## Overview

The Component Library uses a two-level list. The first level contains **Package** information, and each Package can contain multiple components that share the same physical package.

<img width="880" height="852" alt="Component Library hierarchy" src="https://github.com/user-attachments/assets/18d713d9-b410-4c60-a816-dc952862ed7f" />

## Packages and Fiducial Marks

Packages fall into two broad categories:

- **Components**, which are used for normal placement.
- **Fiducial Marks**, which are used by the placement workflow's Fiducial Check feature.

MXPNP currently supports circular Fiducial Marks only. Configure the circle diameter for every Mark package so that later searches can use the correct search range.

<img width="816" height="355" alt="Package and component configuration" src="https://github.com/user-attachments/assets/1fce5578-09f8-44ca-8cd2-ee9ae86d40f6" />

## Component Properties

For components, it is recommended to define the component thickness. During vision recognition, MXPNP adjusts height so that the part remains at the working focal plane while it is inspected.

## Per-Package and Per-Component Vision Settings

Visual-recognition parameters can be overridden for an individual Package or an individual component. Use these overrides for edge cases that require manual tuning before the part can be recognized reliably, then save the working parameters.

MXPNP uses a pre-calibrated automatic vision-recognition strategy. Correct recognition is guaranteed only for official MXPNP hardware. Self-designed hardware may require manual tuning in this area, and not every hardware or component combination can be covered automatically.

<img width="1180" height="880" alt="Vision parameter configuration" src="https://github.com/user-attachments/assets/9d46c170-ae57-407a-bcc3-d3d20fa85a85" />

## Saving Changes

All changes to library data and vision settings must be saved explicitly. Unsaved changes are not persisted.