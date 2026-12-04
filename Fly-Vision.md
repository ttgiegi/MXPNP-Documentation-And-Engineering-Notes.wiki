Fly Vision is new in version 0.0.23. Releases before 0.0.23 do not support it.

## What Fly Vision does

Fly Vision takes the alignment picture while the head is still moving, instead of stopping for a stationary capture. Removing that stop shortens the placement cycle.

Because the picture is taken during motion, the placement position can be slightly less stable than a result from stationary capture.

In-motion capture depends on a global-shutter camera that accepts a hardware trigger. It also depends on a motion controller that can fire the capture pulse at a specific point on the trajectory. Sending that pulse is not a common G-code controller feature, so MXPNP offers Fly Vision only on firmware and controllers that the project maintains itself.

## Exposure advance

Cameras differ in how they respond to the capture pulse, and command delay and exposure delay differ as well. The pulse therefore usually has to be sent before the moment the exposure should occur. Setting that lead time by hand is difficult, and the result is hard to repeat.

MXPNP provides a separate exposure-advance calibration for this lead time. The card is available only on supported hardware.

<img width="761" height="544" alt="Fly Vision exposure advance" src="https://github.com/user-attachments/assets/ee517ff7-130c-40a2-9d97-68828fee6eb0" />

Fill in the parameters the card asks for, then start the calibration. The machine fits the exposure advance automatically. Review the result and save it yourself with **Save to Config**. The software does not save it silently.

The same card has a separate speed limit for the Fly Vision scan. Set that limit on the card. It is saved and used together with the other Fly Vision parameters.

<img width="320" height="240" alt="Fly Vision exposure-advance calibration" src="https://github.com/user-attachments/assets/a54b5be5-278d-4ab6-a09b-9b742fc69817" />

## Turning Fly Vision on

On the camera settings page, select **Enable Fly Vision** to declare that the camera supports a hardware trigger. Cameras are controlled in different ways, so MXPNP limits which models can use this declaration. Save the camera settings and reconnect the machine so the declaration takes effect.

<img width="900" height="564" alt="Enable Fly Vision in camera settings" src="https://github.com/user-attachments/assets/8ca75679-ca2f-4bf5-9f17-e5dd91e5ffea" />

Then, in the component library, set **Vision Capture Mode** to **Fly Vision (In-motion Capture)** for each component that should use in-motion capture, and save the library. Automatic placement uses Fly Vision for those components from then on.

<img width="900" height="564" alt="Enable Fly Vision in the component library" src="https://github.com/user-attachments/assets/1c7fd4e9-86c1-466b-93d0-df264ce27a5a" />
