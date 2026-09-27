## Overview

MXPNP supports two feeder categories: **Auto Feeders** and non-standard **Stripe/Tray Feeders**.

<img width="878" height="859" alt="Auto Feeder configuration" src="https://github.com/user-attachments/assets/42b90739-688d-451d-a4a4-bdeeb2b2a146" />

## Auto Feeders

Auto Feeder support currently integrates Yamaha CL feeders. Installation positions, slot counts, and related machine information are defined in the configuration file and normally should not be changed manually.

This feature relies on an MXPNP-designed control protocol and is not compatible with general-purpose feeder-controller implementations. To use Auto Feeders, use the official MXPNP controller.

<img width="842" height="786" alt="Stripe and Tray Feeder configuration" src="https://github.com/user-attachments/assets/4b9189a1-0061-4923-abaf-033a11331ff2" />

## Stripe and Tray Feeders

Non-standard Stripe and Tray Feeders can be used with self-designed hardware and are subject to far fewer restrictions. They are the appropriate choice when configuring custom feeder mechanisms outside the Auto Feeder protocol.

The MXPNP application provides more detailed in-app guidance for Feeder configuration. Download and explore the software for the full configuration workflow.