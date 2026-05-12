# Task 1 — BP_IsometricCamera

The camera is a free-floating Blueprint Actor placed in the level. It is **not**
attached to any pawn. The Player Controller takes over the view by calling
Set View Target With Blend on this actor at runtime.

---

## Step 1 — Create the asset

1. In the Content Browser navigate to `Content/Camera`.
2. Right-click → **Blueprint Class**.
3. In the **Pick Parent Class** dialog, select **Actor**.
4. Name it **`BP_IsometricCamera`** and double-click to open it.

---

## Step 2 — Add Components

In the **Components** panel (top-left of the Blueprint editor):

1. The root component is called **DefaultSceneRoot**. Leave it as-is.

2. Click **+ Add** → search **Spring Arm** → select **Spring Arm Component**.
   - Rename it **`CameraArm`** in the component list.

3. With `CameraArm` selected, click **+ Add** again → search **Camera** →
   select **Camera Component**.
   - UE will automatically parent the Camera to the selected `CameraArm`.
   - Rename it **`IsometricCamera`**.

The hierarchy should read:
```
DefaultSceneRoot
└── CameraArm (Spring Arm Component)
    └── IsometricCamera (Camera Component)
```

---

## Step 3 — Configure CameraArm defaults in the Details panel

Select `CameraArm` in the Components panel. In the **Details** panel:

| Property | Value |
|---|---|
| Target Arm Length | `1500.0` |
| Socket Offset | `(0, 0, 0)` |
| Target Offset | `(0, 0, 100)` |
| Relative Rotation (Pitch) | `-60.0` |
| Relative Rotation (Yaw) | `0.0` |
| Relative Rotation (Roll) | `0.0` |
| Do Collision Test | **unchecked** |
| Use Pawn Control Rotation | **unchecked** |
| Inherit Pitch | **unchecked** |
| Inherit Yaw | **unchecked** |
| Inherit Roll | **unchecked** |
| Enable Camera Lag | **unchecked** |
| Enable Camera Rotation Lag | **unchecked** |

`Target Offset (0,0,100)` raises the look-at point 100 units above ground,
preventing the camera from staring directly at characters' feet.

"Inherit Pitch/Yaw/Roll" only apply when "Use Pawn Control Rotation" is true;
unchecking them is defensive.

---

## Step 4 — Configure IsometricCamera defaults

Select `IsometricCamera` in the Components panel. In the Details panel:

| Property | Value |
|---|---|
| Relative Location | `(0, 0, 0)` |
| Relative Rotation | `(0, 0, 0)` |
| Constrain Aspect Ratio | unchecked |

No other changes.

---

## Step 5 — Add Variables

Click **+ Variable** in the My Blueprint panel (or press the + icon next to
Variables). Create each variable listed below. For each one:
- Set the **Type** using the type picker in the Details panel on the right.
- Check **Instance Editable** and **Show 3D Widget** where noted.
- Set the **Default Value** (click **Compile** first if the default value field
  is greyed out, then set values).

| Variable Name | Type | Default | Instance Editable | Description |
|---|---|---|---|---|
| `CameraPitch` | Float | `60.0` | Yes | Isometric angle in degrees |
| `ZoomMin` | Float | `500.0` | Yes | Minimum arm length |
| `ZoomMax` | Float | `3000.0` | Yes | Maximum arm length |
| `ZoomSpeed` | Float | `150.0` | Yes | UU per scroll tick |
| `PanSpeed` | Float | `1000.0` | Yes | UU/s for all pan methods |
| `EdgeScrollMargin` | Float | `20.0` | Yes | Pixel threshold from edge |
| `RotationSpeed` | Float | `0.3` | Yes | Degrees per mouse delta unit |
| `FollowInterpSpeed` | Float | `5.0` | Yes | Lerp speed for follow mode |
| `ZoomCurrent` | Float | `1500.0` | No | Runtime zoom (arm length) |
| `bFollowingCharacter` | Boolean | `false` | No | Follow mode toggle |
| `bMMBHeld` | Boolean | `false` | No | Middle mouse button state |
| `bRMBHeld` | Boolean | `false` | No | Right mouse button state |
| `FollowTarget` | Actor Object Reference | `none` | No | Character to follow |
| `PartyManagerRef` | Object Reference → BP_PartyManager | `none` | No | Cache of party manager |

For `PartyManagerRef`: when picking the type, click the type picker, search
**BP_PartyManager**, then in the sub-menu select **Object Reference**. (Complete
BP_PartyManager first, then come back if this step fails.)

---

## Step 6 — Event BeginPlay

Open the **Event Graph**. Locate the **Event BeginPlay** node (if it is not
present, right-click → search "Begin Play" → select **Event BeginPlay**).

### 6a — Take over the player view

1. From the **Event BeginPlay** execution pin, drag out → search
   **Get Player Controller** → select it. Leave **Player Index** at `0`.
2. From the **Get Player Controller** `Return Value` pin, drag out → search
   **Set View Target with Blend** → select it.
3. On **Set View Target with Blend**:
   - **New View Target**: drag a **Get Reference to Self** node (right-click →
     search "Self" → **Get a reference to self**) and connect its output to
     **New View Target**.
   - **Blend Time**: `0.0`
   - **Blend Func**: `VTBlend Linear` (default)
   - Leave other pins at defaults.
4. Connect **Event BeginPlay** → **Set View Target with Blend**.

### 6b — Enable input on this actor

1. From **Set View Target with Blend** execution output, drag out → search
   **Enable Input** → select it (the version on `Actor`, not `Widget`).
2. Connect the **Player Controller** output of the earlier `Get Player Controller`
   node to the **Player Controller** input of **Enable Input**.
   - To reuse the same player controller reference, right-click the
     `Get Player Controller` node → **Add reference pin to Enable Input** if
     that option exists, or simply drag a wire from the same Return Value pin.

### 6c — Add the Input Mapping Context

1. From **Enable Input** execution output, drag out → search
   **Get Player Controller** again → add a second instance.
   
   > Tip: instead of duplicating the node, you can drag the wire from the
   > first `Get Player Controller` Return Value to a **Promote to Variable** to
   > cache it, then use that variable for both Enable Input and the next step.
   > Either approach works.

2. From the controller reference, drag out → search
   **Get Enhanced Input Local Player Subsystem**.
   - ⚠️ In UE5, the exact node may be called **Get Subsystem** with a class
     picker, or it may appear as a dedicated node when dragging from a Player
     Controller reference. Search "Enhanced Input Local Player" if it does not
     appear immediately.

3. From the **Get Enhanced Input Local Player Subsystem** return value, drag
   out → search **Add Mapping Context** → select it.
4. Set **Mapping Context** to **`IMC_Camera`** (the asset created in Task 0).
5. **Priority**: `0`.
6. Connect the execution chain: **Enable Input** → **Add Mapping Context**.

### 6d — Cache the Party Manager reference

1. From **Add Mapping Context** execution output, drag out → search
   **Get Game Mode** → select it.
2. From **Get Game Mode** return value, drag out → search **Cast to
   BP_RPGGameMode** → select it.
3. From the **As BP_RPGGameMode** output pin of the cast, drag out → search
   **Get Party Manager** → select it (the function you will create in Task 3).
4. From **Get Party Manager** return value → right-click → **Promote to
   Variable** → name the variable `PartyManagerRef` (or drag directly to the
   variable you created in Step 5).
5. Connect: **Add Mapping Context** → **Cast to BP_RPGGameMode** →
   **Get Party Manager** → **Set PartyManagerRef**.

> Note: BP_RPGGameMode and its GetPartyManager function must exist before this
> compiles. If you are building in order, leave this section and return to wire
> it after completing Tasks 2 and 3.

### 6e — Bind to OnCharacterSelected

1. After **Set PartyManagerRef**, drag out from its execution pin → search
   **Bind Event to OnCharacterSelected** → select it. (This is an event
   dispatcher binding. The node appears only after PartyManagerRef's type is
   resolved. Drag from `PartyManagerRef` variable → search **Bind Event to
   OnCharacterSelected**.)
2. On the **Bind Event to OnCharacterSelected** node, the **Event** pin needs a
   custom event delegate. Right-click in the graph → search **Add Custom Event**
   → name it **`OnCharacterSelectedCallback`**.
3. The custom event must match the OnCharacterSelected dispatcher signature.
   In the **OnCharacterSelectedCallback** node's Details panel, click **+**
   next to **Inputs** → name the parameter `Character`, type
   **Character Object Reference** (or your character class if you have one;
   use `Character` from Engine for now).
4. Connect the **OnCharacterSelectedCallback** delegate pin to the **Event**
   pin on **Bind Event to OnCharacterSelected**.
5. Connect: **Set PartyManagerRef** → **Bind Event to OnCharacterSelected**.

### 6f — OnCharacterSelectedCallback body

In the **OnCharacterSelectedCallback** event body:

1. Drag the **Character** parameter pin out → **Set FollowTarget** →
   connect **Character** to the variable input.
2. After **Set FollowTarget**, add **Set bFollowingCharacter** → value = `true`.
3. Connect: **OnCharacterSelectedCallback** → **Set FollowTarget** →
   **Set bFollowingCharacter**.

---

## Step 7 — Event Tick

Locate (or add) **Event Tick** in the event graph.

The Tick graph handles: edge scroll panning, follow mode interpolation, and
auto-resume follow when selected character moves.

### 7a — Follow mode interpolation

1. Add a **Branch** node. Connect **Event Tick** → **Branch**.
2. For the **Condition** pin: drag out → **Get bFollowingCharacter** →
   connect.
3. From the **True** output of Branch: add another **Branch** for null check.
   - Condition: from **FollowTarget** variable → drag → **Is Valid** (the
     boolean version, not the macro version) → connect to the second Branch
     condition.
4. From the second Branch **True** output:
   - **Get Actor Location** (no target pin = self) → this is the camera actor's
     current focus location.
   - **Get Actor Location** with **Target = FollowTarget** → this is where we
     want to move.
   - Add a **VInterp To** node.
     - **Current**: connect self actor location.
     - **Target**: connect FollowTarget actor location.
     - **Delta Time**: connect from the **Event Tick** `Delta Seconds` pin.
     - **Interp Speed**: connect **Get FollowInterpSpeed** variable.
   - From **VInterp To** return value → **Set Actor Location** (target = self,
     use the result as New Location).
5. Connect: second Branch True → **Set Actor Location**.

### 7b — Auto-resume follow when selected character moves

Continue in the Tick graph after the follow interpolation section (connect from
the **Set Actor Location** execution output, OR branch off the second Branch's
True chain with a **Sequence** node if you want both operations every frame).

1. Add a **Branch** node.
   - Condition: right-click → **NOT Boolean** → feed `bFollowingCharacter`
     into it. This runs only when follow is OFF.
2. From the **True** (follow is off) pin:
   - **Is Valid** check on **FollowTarget** (Branch on validity).
3. From the valid branch True:
   - Get **FollowTarget** → **Cast to Character** (Engine Character class).
   - From **As Character** → drag → **Get Character Movement** → 
     **Get Velocity** → **Vector Length** → compare (**>**) to `10.0`.
   - Add a **Branch** on that comparison.
4. From the moving-character Branch True:
   - **Set bFollowingCharacter** = `true`.

### 7c — Edge scroll panning

Add this logic to Tick, after the follow/auto-resume section. Use a
**Sequence** node off Event Tick if needed to keep the graph readable.

**Get mouse position:**
1. **Get Player Controller** (index 0) → **Get Mouse Position** → outputs
   **X** (float) and **Y** (float). These are pixel coordinates in the
   viewport.

**Get viewport dimensions:**
2. Right-click → search **Get Viewport Size**. 

   ⚠️ If this exact node does not appear, try: right-click → search
   **Get Game User Settings** → from its return value drag → **Get Screen
   Resolution** (returns an IntPoint). Break that IntPoint to get X and Y.
   The two approaches are equivalent in a shipped game. Flag this if you hit it.
   
   Store the width result in a local float (`ViewW`) and height in (`ViewH`).
   If Get Viewport Size returns integers, convert each with an
   **Integer To Float** node.

**Left edge — pan left:**
3. Add **Branch**: Condition = `MouseX < EdgeScrollMargin`.
4. True branch → **Get Actor Right Vector** → **Break Vector** → zero the Z
   component → **Make Vector** (X=RightX, Y=RightY, Z=0) →
   **Normalize 2D** (or use the full Normalize node) →
   multiply by `-PanSpeed * Delta Seconds` →
   **Set Actor Location** (self, current location + delta vector).
   
   > Note: "Get Actor Right Vector" returns world-space right. Negating it for
   > the left-edge pan moves the focus point left (camera pans left over
   > the world).

**Right edge — pan right:**
5. After left-edge branch merge, add another **Branch**:
   Condition = `MouseX > (ViewW - EdgeScrollMargin)`.
   True → same calculation but with **positive** `PanSpeed * Delta Seconds *
   RightVector`.

**Top edge — pan forward:**
6. **Branch**: `MouseY < EdgeScrollMargin`.
   True → **Get Actor Forward Vector** → zero Z → normalize →
   `+PanSpeed * DeltaSeconds` → add to actor location.
   
   > Mouse Y = 0 is the top of the screen; the camera's forward vector
   > (projected to XY) points "into" the scene. Panning forward when the
   > mouse is at the top of the screen moves the focus toward screen-top,
   > which is the expected behaviour.

**Bottom edge — pan backward:**
7. **Branch**: `MouseY > (ViewH - EdgeScrollMargin)`.
   True → negative forward vector pan.

**Auto-disable follow on edge scroll:**
8. Each of the four True branches that actually moves the actor should also
   call **Set bFollowingCharacter** = `false` immediately before the
   Set Actor Location call.

---

## Step 8 — Input Action Events

These events are generated by the Enhanced Input bindings in
**BP_RPGPlayerController** (Task 3), which calls functions on this actor.
We define the functions here; the controller wires them up.

### 8a — Function: ZoomCamera

1. In the **My Blueprint** panel → **Functions** section → click **+**.
2. Name it **`ZoomCamera`**.
3. Open the function graph (double-click).
4. Add an **Input** parameter: click **+** in the function Details panel →
   name it `ZoomDelta`, type **Float**.
5. Graph:
   - **Get ZoomCurrent** → subtract `ZoomDelta * ZoomSpeed` →
     **Clamp (Float)** with Min = `ZoomMin`, Max = `ZoomMax` →
     **Set ZoomCurrent**.
   - After Set ZoomCurrent → **Get CameraArm** (the component reference) →
     **Set Target Arm Length** → connect ZoomCurrent to the value.
6. Return pin at end.

> The subtraction means positive scroll delta (wheel up) decreases arm length
> (zooms in). Negate the delta in the caller if you prefer the opposite.

### 8b — Function: PanCameraByDelta

1. Add a new function → name **`PanCameraByDelta`**.
2. Inputs: `DeltaX` (Float), `DeltaY` (Float).
3. Graph:
   - **Get Actor Right Vector** → zero Z → normalize → multiply by
     `DeltaX * PanSpeed * -1` → store as local `PanRight`.
     (Negated so drag-right moves world right, feeling natural.)
   - **Get Actor Forward Vector** → zero Z → normalize → multiply by
     `DeltaY * PanSpeed * -1` → store as local `PanForward`.
   - **Get Actor Location** → add PanRight → add PanForward →
     **Set Actor Location**.
   - **Set bFollowingCharacter** = `false`.

   > ⚠️ The pan feel depends heavily on your screen DPI and sensitivity.
   > Multiply DeltaX/DeltaY by a configurable `MMBPanSensitivity` float
   > variable (default 1.0) if you find you need tuning. The raw mouse
   > delta from Enhanced Input is in pixels and can be large.

### 8c — Function: RotateCamera

1. Add new function → name **`RotateCamera`**.
2. Input: `YawDelta` (Float).
3. Graph:
   - **Get Actor Rotation** → **Break Rotator** → take only the **Yaw** value.
   - Add `YawDelta * RotationSpeed` to Yaw.
   - **Make Rotator** (Pitch=0, Yaw=new yaw, Roll=0).
   - **Set Actor Rotation** (self).

   > Pitch is NOT changed. The isometric pitch is fixed on the spring arm. The
   > actor's pitch and roll are always 0; only yaw changes during orbit.

### 8d — Function: SetFollowTarget

1. Add new function → name **`SetFollowTarget`**.
2. Input: `NewTarget` (Actor Object Reference).
3. Graph:
   - **Set FollowTarget** = NewTarget.
   - **Set bFollowingCharacter** = `true`.

---

## Step 9 — Compile and Save

Click **Compile** (top toolbar). Resolve any errors (most will be from
unresolved references to BP_RPGGameMode/BP_PartyManager — complete those tasks
then return). Click **Save**.

---

## Step 10 — Place in Level

1. In the **Content Browser**, navigate to `Content/Camera`.
2. Drag **BP_IsometricCamera** into the level viewport. Place it somewhere
   above the center of your play area — the exact position does not matter
   because BeginPlay logic overrides the view anyway.
3. In the **World Outliner**, select the placed actor. In Details, verify the
   defaults match what you set in Step 5.

---

## Architecture notes

- The actor's root position is the **focus point** — the world location the
  camera orbits around and pans to. It lives on the ground plane (Z ≈ 0).
- The spring arm extends backward and upward from that point at the configured
  pitch, placing the camera behind and above.
- Zoom changes arm length; orbit changes actor yaw; pan changes actor XY location.
- The camera never changes its own pitch at runtime. To change the isometric
  angle, change the spring arm's Relative Rotation Pitch in the Details panel,
  or add a runtime function that reads `CameraPitch` and sets the spring arm
  pitch to `-CameraPitch`.
