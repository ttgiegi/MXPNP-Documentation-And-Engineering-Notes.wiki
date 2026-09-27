# First Production Run

This page shows the basic workflow for starting a production run after MXPNP and the machine have already been fully prepared. It is an operational overview, not a configuration guide.

## Before you start

Production execution requires a valid production authorization from the author. Without authorization, MXPNP remains available in Preview mode, but a production run cannot be started.

Before proceeding, confirm all of the following:

- The machine is correctly configured, connected, homed, and able to perform its normal functions.
- Compatible nozzle tips are configured for the components to be placed.
- The component and package libraries contain the required component information.
- The required feeders are configured and ready to supply their assigned components.

Do not start production until the work area is clear and the machine's state is understood.

## The Task workflow

Production preparation is performed from the **Task** panel. Its three stage buttons represent the normal order of work:

1. **Stage 1 - Board**: import and prepare board placement data.
2. **Stage 2 - Placement**: create and configure the placement task.
3. **Stage 3 - Ready**: start the prepared production task.

## 1. Import board data in Stage 1

Open the **Board** stage and import the original placement-coordinate file. CSV is recommended as the source format for describing a PCB.

MXPNP converts the imported source data and loads it into its own library. During import, it also creates component and package entries that do not already exist in the library.

For the most efficient workflow, review and edit the CSV before importing it. A well-prepared source file usually avoids later corrections. Stage 1 provides only limited editing capabilities, so it should not be treated as the primary place to repair source data.

<img width="900" alt="Stage 1 Board page" src="https://github.com/user-attachments/assets/90be87b3-9b81-4165-82ed-650373ae2398" />

## 2. Create the placement task in Stage 2

Move to **Stage 2 - Placement** to create the placement task. MXPNP uses the term **Recipe** for this task definition.

A Recipe can reference one or more sets of metadata imported in Stage 1. It can be saved and loaded again for future production runs.

Complete the information required for the current task, including:

- The task origin.
- Which components or placements are included in the run.
- Any other placement settings required by the selected board data and machine setup.

Stage 2 is where the essential details of the production task are finalized. You can explore the additional task-configuration functions as needed. Preview mode does not prevent this setup work; it only prevents the actual production run from starting without authorization.

<img width="900" alt="Stage 2 Placement page" src="https://github.com/user-attachments/assets/76e0b9d5-5e7a-4ad7-8730-45cd9bebe2f6" />

## 3. Start production in Stage 3

When all required task settings are complete, open **Stage 3 - Ready**. This stage intentionally presents a single start button.

Click the button to execute the prepared placement task.

<img width="900" alt="Stage 3 Ready page" src="https://github.com/user-attachments/assets/d111e772-6f18-4a15-843d-83d0bdf3be59" />

## Basic sequence

1. Confirm the authorization, machine, nozzle tips, libraries, and feeders are ready.
2. In Stage 1, import the prepared board CSV.
3. In Stage 2, create or load a Recipe and complete the required placement settings.
4. In Stage 3, start the prepared task.

Monitor the machine throughout the run and use the emergency stop if the machine behaves unexpectedly.