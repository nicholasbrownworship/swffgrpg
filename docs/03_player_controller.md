# Task 1 (continued) — BP_RPGPlayerController

The player controller owns the Enhanced Input bindings and translates raw input
into function calls on BP_IsometricCamera. This keeps input logic out of the
camera actor and gives BP_RPGGameMode a single player-controller class to assign.

---

## Step 1 — Create the asset

1. In the Content Browser navigate to `Content/Core`.
2. Right-click → **Blueprint Class**.
3. In **Pick Parent Class**, expand **All Classes** at the bottom of the dialog
   and search **Player Controller**. Select **Player Controller**.
   (Do NOT pick the top-level shortcuts — they will show generic Actor etc.
   Expand All Classes to find the correct parent.)
4. Name it **`BP_RPGPlayerController`** and open it.

---

## Step 2 — Add Variables

| Variable Name | Type | Default | Description |
|---|---|---|---|
| `CameraRef` | Object Reference → BP_IsometricCamera | none | Cached camera reference |
| `bMMBDown` | Boolean | false | Tracks MMB held state |
| `bRMBDown` | Boolean | false | Tracks RMB held state |

For `CameraRef` type: in the variable picker, search **BP_IsometricCamera**,
then choose **Object Reference**.

---

## Step 3 — Event BeginPlay

### 3a — Add Mapping Context

1. Locate **Event BeginPlay** in the event graph.
2. Drag from the execution pin → **Get Enhanced Input Local Player Subsystem**.

   ⚠️ This node may not appear when right-clicking freely. Instead:
   - Add a **Get Player Controller** node (index 0) → from its return value
     drag out → search **Get Enhanced Input Local Player Subsystem**.
   
   OR:
   - From the **self** reference (right-click → "Get Reference to Self") →
     drag from the result → search the same. (PlayerController IS its own
     PC, so dragging from self works.)
   
   If neither works: right-click → search "Subsystem" → look for an
   **Enhanced Input** entry. ⚠️ Flag this if the node name differs in 5.7.

3. From the subsystem return value → **Add Mapping Context**.
4. **Mapping Context** = `IMC_Camera`.
5. **Priority** = `0`.
6. Connect: **Event BeginPlay** → **Add Mapping Context**.

### 3b — Cache the camera reference

1. After **Add Mapping Context** execution:
2. **Get All Actors Of Class** → **Actor Class** = `BP_IsometricCamera`.
3. From the **Out Actors** array pin → **Get (a copy)** (array element at
   index 0) → right-click result → **Promote to Variable** → name `CameraRef`.
   
   Connect: **Add Mapping Context** → **Get All Actors Of Class** →
   **Get [0]** → **Set CameraRef**.

   > This finds the camera actor you placed in the level. It relies on the
   > camera being present in the level before BeginPlay. If the level has no
   > placed camera, the reference will be null and input functions will silently
   > fail. Ensure BP_IsometricCamera is placed in the level (Task 1, Step 10).

---

## Step 4 — Zoom Input (IA_CameraZoom)

In the event graph, right-click → search **`IA_CameraZoom`** → select
**Enhanced Input Action IA_CameraZoom**. A node with Triggered/Started/
Ongoing/Canceled/Completed pins appears.

1. Use the **Triggered** execution pin (fires every frame the wheel is scrolled).
2. From the `Action Value` output pin (this is a Vector; X holds the 1D value
   for an Axis1D action) → **Break Vector** → take the **X** float.
3. From **X**: drag out → you can use it directly or multiply by -1.0 if you
   want to invert scroll direction. Connect to a **Multiply** node with -1.0
   if inversion is desired (scroll up = zoom in is the default; test and adjust).
4. **Get CameraRef** → **Is Valid** (macro version, with Valid/Invalid exec
   pins) → from **Is Valid** exec:
5. From **Is Valid** exec pin → Call **ZoomCamera** function on CameraRef.
   - From CameraRef pin drag → search **Zoom Camera** → select it.
   - Connect **X** (or negated X) to the **ZoomDelta** input.

Connect: **IA_CameraZoom Triggered** → **Is Valid (CameraRef)** → **Zoom Camera**.

---

## Step 5 — MMB Held State (IA_CameraMMB)

1. Right-click → search **`IA_CameraMMB`** → **Enhanced Input Action IA_CameraMMB**.
2. **Started** exec pin → **Set bMMBDown** = `true`.
3. **Completed** exec pin → **Set bMMBDown** = `false`.

---

## Step 6 — RMB Held State (IA_CameraRMB)

1. Right-click → search **`IA_CameraRMB`** → **Enhanced Input Action IA_CameraRMB**.
2. **Started** → **Set bRMBDown** = `true`.
3. **Completed** → **Set bRMBDown** = `false`.

---

## Step 7 — Mouse Delta (IA_CameraMouseDelta)

This single action feeds both MMB pan and RMB rotation, gated by the two
bool flags.

1. Right-click → search **`IA_CameraMouseDelta`** →
   **Enhanced Input Action IA_CameraMouseDelta**.
2. Use the **Triggered** pin.
3. **Action Value** is a Vector; for Axis2D actions, X = horizontal mouse
   delta, Y = vertical mouse delta.
   - **Break Vector** the Action Value → save X as `MouseDX`, Y as `MouseDY`.

### MMB pan branch:

4. **Branch** → Condition = **Get bMMBDown**.
5. True → **Is Valid** on CameraRef → **Is Valid** exec →
   Call **Pan Camera By Delta** on CameraRef.
   - DeltaX = `MouseDX`, DeltaY = `MouseDY`.

### RMB rotation branch:

6. After the MMB branch (connect from the MMB Branch False, OR use a Sequence
   node off the Triggered exec so both always evaluate):

   Using **Sequence** is cleaner here:
   - Replace the direct Triggered→Branch connection with
     **Triggered → Sequence**.
   - **Then 0** output → MMB Branch.
   - **Then 1** output → RMB Branch.

7. **Branch** → Condition = **Get bRMBDown**.
8. True → **Is Valid** on CameraRef → **Is Valid** exec →
   Call **Rotate Camera** on CameraRef.
   - **YawDelta** = `MouseDX`.
   
   > Vertical mouse delta (MouseDY) is intentionally ignored during rotation.
   > The isometric pitch is fixed.

---

## Step 8 — Compile and Save

Compile, resolve errors, save.

---

## ⚠️ Notes

- Right-click → "Input Action" events in Blueprint require the Enhanced Input
  plugin to be active and the IA asset to exist. If the event does not appear
  in the context menu, verify Plugin and Project Settings from Task 0, Step 1.
- If the context menu shows a plain **Input Action** event (the legacy type)
  rather than an Enhanced one, the Default Input Component Class setting from
  Task 0 was not applied and a restart is needed.
