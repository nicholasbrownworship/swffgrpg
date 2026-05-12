# Task 0 — Input Actions and Mapping Context

Complete this before any Blueprint work. Every input action and mapping must
exist before it can be referenced inside a Blueprint graph.

---

## Step 1 — Enable Enhanced Input (verify it is already on)

1. Menu bar → **Edit → Plugins**.
2. Search **Enhanced Input**. Confirm it is enabled. If not, enable it and
   restart the editor.
3. Menu bar → **Edit → Project Settings → Engine → Input**.
4. Under **Default Classes**, confirm:
   - **Default Player Input Class** = `EnhancedPlayerInput`
   - **Default Input Component Class** = `EnhancedInputComponent`
   If they still show the legacy classes, change both and restart.

---

## Step 2 — Create folder structure

In the **Content Browser**:

1. Right-click `Content` → **New Folder** → name it `Input`.
2. Inside `Content/Input`, right-click → **New Folder** → name it `Actions`.
3. Right-click `Content` → **New Folder** → name it `Camera`.
4. Right-click `Content` → **New Folder** → name it `Core`.

---

## Step 3 — Create IA_CameraZoom

This action captures the scroll wheel and drives zoom level.

1. In the Content Browser navigate to `Content/Input/Actions`.
2. Right-click empty space → **Input → Input Action**.
3. Rename the new asset **`IA_CameraZoom`** and double-click to open it.
4. **Value Type**: `Axis1D (float)`.
5. Leave all other settings at defaults.
6. Save and close.

---

## Step 4 — Create IA_CameraMMB

This action detects the middle mouse button being held. It is used to gate
panning logic in the player controller.

1. Navigate to `Content/Input/Actions`.
2. Right-click → **Input → Input Action** → name it **`IA_CameraMMB`**.
3. Open it. **Value Type**: `Digital (bool)`.
4. Save and close.

---

## Step 5 — Create IA_CameraRMB

This action detects the right mouse button being held. It is used to gate
rotation logic.

1. Navigate to `Content/Input/Actions`.
2. Right-click → **Input → Input Action** → name it **`IA_CameraRMB`**.
3. Open it. **Value Type**: `Digital (bool)`.
4. Save and close.

---

## Step 6 — Create IA_CameraMouseDelta

This action captures frame-to-frame mouse movement as a 2D vector. It is
shared by both panning (when MMB is held) and rotation (when RMB is held).

1. Navigate to `Content/Input/Actions`.
2. Right-click → **Input → Input Action** → name it **`IA_CameraMouseDelta`**.
3. Open it. **Value Type**: `Axis2D (Vector2D)`.
4. Save and close.

---

## Step 7 — Create IMC_Camera

1. Navigate to `Content/Input`.
2. Right-click → **Input → Input Mapping Context** → name it **`IMC_Camera`**.
3. Double-click to open it.

### Add mapping: IA_CameraZoom → Mouse Wheel Axis

1. Click the **+** button next to **Mappings** to add a new row.
2. Click the dropdown that appears (it will say "None") → select **`IA_CameraZoom`**.
3. Expand the mapping row by clicking the arrow on its left.
4. Click the key slot (it shows a keyboard icon and "None") → in the listener
   that appears, **scroll the mouse wheel** to bind **Mouse Wheel Axis**.
5. The scroll wheel provides positive values for scroll-up and negative for
   scroll-down. No modifiers are needed.

### Add mapping: IA_CameraMMB → Middle Mouse Button

1. Click **+** on Mappings → select **`IA_CameraMMB`**.
2. Expand the row → click the key slot → press the **middle mouse button** to
   bind it.

### Add mapping: IA_CameraRMB → Right Mouse Button

1. Click **+** on Mappings → select **`IA_CameraRMB`**.
2. Expand the row → click the key slot → click with the **right mouse button**
   to bind it.

### Add mapping: IA_CameraMouseDelta → Mouse XY 2D-Axis

1. Click **+** on Mappings → select **`IA_CameraMouseDelta`**.
2. Expand the row → click the key slot → inside the listener, move the mouse
   slightly to trigger the **Mouse XY 2D-Axis** binding. It will appear in
   the list; select it. If the listener does not auto-capture it, use the
   keyboard shortcut icon to browse and search **Mouse XY 2D-Axis**.

4. Save and close `IMC_Camera`.

---

## ⚠️ UE5.7 note

The node names "Mouse Wheel Axis" and "Mouse XY 2D-Axis" are the binding names
as of UE5.1–5.5. They should be present in 5.7 but if the exact strings differ
in your version, search for "Wheel" and "XY" respectively in the key listener.
