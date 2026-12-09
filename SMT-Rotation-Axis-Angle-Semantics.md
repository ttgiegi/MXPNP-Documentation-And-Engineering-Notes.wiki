A coordinated move is doing what it is supposed to do when a slow rotary axis stretches the whole segment. On an SMT machine the useful question is whether that rotation was required by the process.

This note records two planning changes made from that question, and the machine logs from 8 December 2026 that show what each one did. Both changes leave the G-code coordinated move in place. They change which angle the host asks for.

<img alt="Before: a large nozzle rotation holds the coordinated XY move to the rotary axis" src="https://raw.githubusercontent.com/wiki/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/coordinated-slowdown.gif" width="720" />

*Before. The nozzle still has a large rotation to make, and the XY travel in the same segment waits for it.*

<img alt="After: the same class of travel without the extra nozzle rotation" src="https://raw.githubusercontent.com/wiki/ttgiegi/MXPNP-Documentation-And-Engineering-Notes/optimized-motion.gif" width="720" />

*After. The extra rotation is gone, so the coordinated XY move is no longer paced by it.*

## 1. The motion that showed up on the machine

On a real pick, a large rotation on the nozzle did not only slow the rotary axis. The XY positioning in the same command slowed with it.

That is not evidence that X and Y lack speed. Raising the rotary speed and acceleration can shrink the penalty, and it does not answer why the pick asked for that much rotation in the first place.

The logs below are from that machine, on serial `COM9`. Nozzle rotation letters are `A` for N1 and `B` for N2. Both axes are inverted on the wire, so the sign in `G0` is opposite the logical nozzle angle. `G92` only relabels the same physical pose. It is not a second move.

## 2. Why one rotary axis sets the time of the whole move

A common G-code coordinated segment is one command with one feed. Every axis named in it is expected to arrive together.

Take a segment that asks for 100 mm in X, 20 mm in Y, and 180° on A. If A is the slow axis, it is the segment time. The controller lowers the feed of the other axes so they do not finish early and leave A behind.

X and Y can be capable of a much shorter move and still take the rotary time. That is the coordination constraint working, not a failure of it. The constraint is what keeps a trajectory, a relative pose, or a safe approach consistent while several axes move. A nozzle traveling between a feeder and a pad still wants that.

The process question is separate: does this pick, or this place, actually need the rotation that was put into the segment?

For many SMT placements the answer is no.

Splitting the fast axes and the slow axis into separate commands does not remove the wait. The next Z descent still needs the nozzle at its angle. The wall-clock time is still the slow axis, with an extra stop between the commands. The overlap that a coordinated segment already gives you, when the rotation would have finished inside the XY time, is lost. The limit remains the motor and the way the controller runs that axis.

## 3. Shortest path and coordinate relabeling were already in place

MXPNP already folds a rotary target onto the shorter arc, and it already uses `G92` so the controller coordinate does not walk out of range. OpenPnP does the same class of thing: a wrap to the shorter way, and a global offset after the axis has passed a limit. Those are general motion-axis tools. They were not the missing piece.

A 270° pad from 0° is already commanded as about −90°. A 180° pad is already commanded as about 180°. Shortest path cannot make 180° into a small move, because both directions are the same length.

On this machine the empty return to the same feeder XY, about 30 mm, made the distinction obvious:

| Nozzle angle on the way back | Command | Acceleration | Feed | Segment, roughly |
| --- | --- | --- | --- | --- |
| Already at 0° | `A-0.0000` | `M204 S10010.1` | `F32646.0` | 0.11 s |
| Just after a 180° place, logical angle near 180° | `G0 X55.3912 Y89.2403 A-360.0000`, then `G92 A-0.0000` | `M204 S493.2` | `F5918.2` | 0.50 s |

The second line is about 180° of rotation on an empty nozzle. The XY distance is the same. The feed falls to about one fifth, and that one segment costs about 0.39 s more. Nothing about the part's final pose required it.

## 4. An axis coordinate and an SMT pose are different objects

A general rotary axis is a coordinate with a history. Turning from 0° to 360° can leave the shaft, a cable, or a hose in a different mechanical state even when the angle looks the same on a circle. Those coordinates are not interchangeable just because they differ by 360°.

A round nozzle is a different object. For the pose of the tool itself, 40° and 400° are the same orientation. At the feeder, the process usually does not require the empty nozzle to arrive at one particular angle. It has to pick the part. The angle the part already has in the feeder is a description of the part, not a target coordinate for the nozzle.

Three numbers stay separate:

1. **Nozzle angle.** The rotary axis as it is now.
2. **Feeder angle.** The pose of the part as it sits in the feeder. On this machine, 0° means the long edge along machine X.
3. **Placement angle.** The pose the part must have on the board.

Runout, pick offset, and vision still matter, and they are applied at the nozzle angle that is actually commanded. They do not collapse these three numbers into one.

## 5. The pick no longer treats the feeder angle as a nozzle target

This is the first change. It is a correction of what the pick angle means.

Previously the feeder pose was copied into the pick location, so an empty nozzle rotated to that angle on the way to the feeder and rotated again on the way to the pad.

Take a nozzle sitting at 270°, a part at 0° in the feeder, and a pad that wants the part at 90°:

1. Rotate the empty nozzle from 270° to 0°.
2. Pick.
3. Rotate from 0° to 90°.
4. Place.

The first rotation does not change the part's final pose. The part was at 0° either way. The host had read "the part's pose in the feeder" as "the angle the nozzle must reach before it may pick."

For a round nozzle, with no tool or process constraint that demands a particular angle before the pick, the nozzle keeps the angle it already has:

1. Pick at 270°.
2. The part's required turn is the short difference from the feeder pose to the selected placement pose: shortest(90° − 0°) = +90°.
3. The nozzle command is the pick angle plus that difference: 270° + 90° = 360°, the same pose as 0°.
4. Place.

The part was grasped with the nozzle at 270° and the part at 0°, so the part sits 90° ahead of the nozzle. After the nozzle turns +90°, the part is at 90° on the board. The empty 270° unwind is gone. The remaining 90° is the part's own turn, and it still belongs in the coordinated segment.

The same rule in general is:

`nozzle command = nozzle angle at the successful pick + shortest(selected part angle − feeder part angle)`

After this change, and before the 180° option below was enabled, the return to the feeder no longer carried A or B. Two lines from the 23:12 run:

```text
G0 X55.3594 Y89.1957 F32630.7
G0 X25.8463 Y90.5674 F60983.0
```

The host log for the same behavior, from the later run, is explicit:

```text
Pick keeps the current nozzle angle. Nozzle=N2, NozzleAngle=182.497, FeederPartAngle=0
G0 X25.8463 Y90.5674 F55536.9
```

The controller is unchanged. There is no uncoordinated command. The host stopped asking for a rotation the process did not need.

This is not a rule that a pick must never rotate. A non-round nozzle, a keyed tool, or a feeder that requires a particular presentation can still command an angle before the pick. The tool and the process decide that. The feeder's part pose does not decide it by default.

## 6. A declared 180° symmetry can remove a real, unnecessary half-turn

This is the second change. It does not reinterpret the feeder. It uses a symmetry the part actually has.

A typical chip resistor, a non-polar capacitor, or some inductors are unchanged in process terms when rotated 180°. If 0° means the long edge along X, then 0° and 180° are one pose, and 90° and 270° are the other. A 90° change is still a real rotation. Symmetry does not remove it.

If the board asks for 181° and the nozzle is at 0°, the ordinary short-path command is still about 180°. When the part is marked as allowing a 180° equivalent, the host compares the two poses and keeps the one with the smaller travel. Here that is 1°.

The mark is a part-library property, **Allow 180° equivalent placement**. It defaults off. The host does not infer it from a rectangular body. A diode, a pin-1 part, or an asymmetric pad must leave it off. Turning it on is a statement that the process direction is unchanged.

Vision is not skipped in the rule, even though the logs below skipped it. The two candidate poses are compared after the measured residual, and the eccentric offset is rotated by the nozzle travel of the pose that was selected. Choosing the equivalent and then forgetting the camera would place the part at the wrong angle.

With the property still off, R8 on the 23:12 run shows the half-turn that shortest path cannot avoid. The pad is 180.100°, the nozzle command is about −179.8°, and the wire is:

```text
A179.8002
F5750
```

With the property on, C2 on the 23:19 run is the same class of pad. The nozzle was already at 182.397°:

```text
[PlacementRotation] Placement=Pick Place for QR REEADER:0:C2, Allow180=True,
  Pad=180.099887, SelectedPart=0.099887, NozzleDelta=0.099887, NozzleTarget=182.497187
G0 X54.8609 Y229.8611 B-182.4972 F48000.2
```

`B` is inverted, so `B-182.4972` is logical +182.497°. The nozzle moves about 0.1°. The part lands at 0.100°, which is 180° from the pad angle and the same long-edge direction for this 0805. On the earlier run of this placement, with the property off, the same pad was a half-turn at `F28148`.

A 90° pad stays a 90° move. R3 on the same run, property on:

```text
[PlacementRotation] ... Allow180=True, Pad=270.099887, SelectedPart=-89.900113,
  NozzleDelta=-89.900113, NozzleTarget=92.597075
G0 ... B-92.5971 ...
M204 S3982
F41359.7
```

The feed is lower because the nozzle really turns about 90°. That is the part orientation, not an empty unwind. The small bias in the pad angle (0.099887°) can make −89.900° a fraction of a degree shorter than +90.100°, so a 90° pad may be stored as its 180° partner. The travel is still about 90°.

## 7. The two changes are not one algorithm

| | Pick-angle semantics | 180° equivalent placement |
| --- | --- | --- |
| What it changes | The empty nozzle is no longer sent to the feeder part angle | For a part that declares the symmetry, the host chooses the equivalent pose with the shorter travel |
| What it removes | Rotation that came from reading the feeder pose as a nozzle target | A half-turn the part does not need |
| What it leaves | The real turn from the grasped pose to the pad | A 90° pad change, and every polarized part |

Both exist so the rotary axis is asked only for motion the process needs, and so that axis stops setting the time of a coordinated segment when the rotation was never required.

On this recipe, with vision skipped, the two changes together measured about 26.5% faster than the same recipe before them. That number is one board, not a general rate. Most of it is ordinary non-polar parts, which is where the second change applies. The 90° placements are still in the cycle.

## 8. Leave the coordinated move alone until the pose is right

An uncoordinated mode looks like a direct answer: let X and Y run at their own limits while A turns. It pulls in a different set of questions. The controller has to support the mode. The host has to know which later action depends on which axis. Z must not descend, and the part must not meet the board, before the nozzle angle is actually there. A controller that blends or replans the segments the host just split will put the axes back into one coordinated move.

OpenPnP's planner has an option for uncoordinated motion in the safe-Z zone. Its purpose is corner blending and overshoot, and the segment still ends when the slowest axis ends. A normal G-code motion type does not even keep the option; the profile is forced back to one coordinated command. That matches the observation above. Waiting on the slow axis is still the cycle, and splitting the axes does not remove the wait before the nozzle may come down.

The path taken here checks the pose first. If a rotation has no process meaning, the coordinated segment should not contain it. The existing G-code interface and the arrival-together constraint stay as they are. The host hands the motion layer a target that the SMT process can justify.

Shortest path and `G92` remain the motion layer's job. Deciding which pose is the target is the process layer's job.

## 9. What the angle means

The rotary axis did not get faster, and the controller did not change its coordination rule.

What changed is the meaning of the angle in an SMT cycle:

- The nozzle angle is the machine state.
- The feeder angle is the part's pose at pickup.
- The placement angle is the part's pose on the board.
- The rotation to command is the short path from the nozzle state to the pose the process actually selected.

Once those are kept apart, some moves that looked mandatory are empty. A declared 180° symmetry removes a further set of half-turns, and only those. The coordinated move then spends its time on the travel the placement still requires.

The effective version of this optimization is a rotation the machine no longer performs.
