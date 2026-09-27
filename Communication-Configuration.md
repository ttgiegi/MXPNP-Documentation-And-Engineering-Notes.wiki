<img width="1426" height="893" alt="Communication configuration" src="https://github.com/user-attachments/assets/177aa212-db2b-457d-a869-c9cc632b2d8d" />

## Overview

The Communication Configuration module manages all communication resources used by MXPNP. Communication settings are consumed by reference: multiple configuration sets can exist in the system at the same time, while each feature or device explicitly references the configuration it should use. This keeps communication resources reusable without making the active configuration ambiguous.

## Supported Transport

Serial communication is the primary and recommended transport for MXPNP at this time. TCP connections can be created, but TCP control has not yet been fully validated with a production controller. Treat TCP as an experimental feature and do not use it for primary machine control unless you understand the associated risks and have completed your own validation.

## Serial Ports

MXPNP actively scans for serial ports available on the system. If an expected hardware port is not shown, first verify that Windows Device Manager detects the hardware correctly.

The default serial configuration is suitable for most installations and normally does not need to be changed. Do not modify serial settings unless you know exactly why the change is required and what effect it has on the connected controller.

For hardware developed by the MXPNP author, the default communication settings work as intended. If you purchased an official complete machine or mainboard kit, no additional changes should be necessary here.

## Optional Heartbeat Detection

Heartbeat detection can be enabled to check whether the connected controller remains online. This feature is experimental. Leave it disabled unless you understand its purpose, the expected controller behavior, and the consequences of enabling it.

## Saving Changes

Changes to communication settings do not affect later connections until **Save to Configuration** is selected. Unsaved changes are deliberately discarded. This is an intentional design boundary that prevents temporary edits from silently becoming persistent machine settings.