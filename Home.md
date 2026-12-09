# MXPNP Documentation

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/raw/main/branding/c02/mxpnp-white.svg">
    <img src="https://github.com/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/raw/main/branding/c02/mxpnp.svg" alt="MXPNP — by MX TECH / 萌新科技" width="480">
  </picture>
</p>

[Official C02 SVG assets](https://github.com/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/tree/main/branding/c02)

Welcome to the MXPNP documentation.

MXPNP is a self-developed desktop pick-and-place platform designed around an integrated machine, automated calibration, and a controlled production workflow.

This documentation contains user guides, troubleshooting information, and selected engineering notes from the development of MXPNP.

## Getting Started

New to MXPNP?

- [Installation and First Launch](Installation-and-First-Launch)
- [Basic Machine Operation](Basic-Machine-Operation)
- [First Production Run](First-Production-Run)

## User Guide

- Main Interface
- Machine Configuration
  - [Communication Configuration](Communication-Configuration)
  - [Device Settings](Device-Settings)
- Board & Placement
- Parts & Feeders
  - [Component Library](Component-Library)
  - [Feeders](Feeders)
- Nozzles
  - [Nozzle and Nozzle Tip](Nozzle-and-Nozzle-Tip)
- Cameras & Vision
  - [Camera Configuration](Camera-Configuration)
- Calibration
  - [Calibration Center](Calibration-Center)
- Production
- Recovery & Troubleshooting

## Engineering Notes

MXPNP is also an engineering project. These notes document selected design decisions, experiments, and lessons learned.

- [SMT Rotation-Axis Angle Semantics](SMT-Rotation-Axis-Angle-Semantics)
- Machine Architecture
- Vision Architecture
- Shared-Z Toolhead
- Feeder System
- Motion & Vibration Characterization
- Calibration Philosophy
- Authorization Architecture

## Troubleshooting

Common problems and diagnostic information.

- Camera
- Feeder
- Vacuum
- Motion
- Vision
- Production
- Authorization

## OpenPnP as a Reference

MXPNP grew out of the author's long-term experience building custom pick-and-place machines with OpenPnP, beginning around the OpenPnP 1.0 era. That work made clear both the value of OpenPnP's flexibility and the practical amount of configuration and system-level reasoning it asks of the machine builder.

OpenPnP remains an important reference and learning resource. Its configurability supports a broad range of hardware and unusual machine designs, and its architecture and computer-vision capabilities show how real pick-and-place problems can be decomposed in a general-purpose system. This complexity is a consequence of that goal, not a defect.

MXPNP explores a different trade-off. It deliberately constrains some choices, moves selected system-level reasoning into the software, and aims to reduce the cognitive burden for machine operators and users. It is not intended to replace OpenPnP's generality.

- [OpenPnP Project](https://github.com/openpnp/openpnp)
- [OpenPnP Documentation](https://github.com/openpnp/openpnp/wiki)
- [OpenPnP Website](https://openpnp.org/)

## Project Status

This documentation tracks the current MXPNP Preview release. Some features and documentation may change between preview versions.

## Contact

For questions, bug reports, or engineering discussion, please use the repository's [Issues](https://github.com/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/issues) page.
