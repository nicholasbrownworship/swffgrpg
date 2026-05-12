# Task 3 — BP_RPGGameMode

BP_RPGGameMode spawns BP_PartyManager at runtime, holds a reference to it, and
assigns BP_RPGPlayerController as the player controller class. The camera sets
its own view target from within its own BeginPlay (see Task 1), so the game
mode only needs to manage the party manager.

---

## Step 1 — Create the asset

1. Navigate to `Content/Core`.
2. Right-click → **Blueprint Class** → expand **All Classes** → search
   **Game Mode Base** → select it.
3. Name it **`BP_RPGGameMode`** and open it.

---

## Step 2 — Class Defaults

Click the **Class Defaults** button in the Blueprint toolbar (or it may be
labeled **Defaults** in some versions).

In the **Details** panel:

| Setting | Value |
|---|---|
| **Player Controller Class** | `BP_RPGPlayerController` |
| **Default Pawn Class** | `None` (no pawn — camera is the view) |
| **HUD Class** | leave as default for now |
| **Game State Class** | leave as default for now |

> Setting Default Pawn Class to None prevents UE from spawning a default pawn
> and fighting with the camera for view target ownership.

---

## Step 3 — Add Variables

| Variable Name | Type | Default | Description |
|---|---|---|---|
| `PartyManagerRef` | Object Reference → BP_PartyManager | none | Spawned instance |

---

## Step 4 — Function: GetPartyManager

1. In **My Blueprint** → **Functions** → click **+** → name **`GetPartyManager`**.
2. No inputs.
3. Add an **Output** parameter: name `ReturnValue`, type
   **BP_PartyManager Object Reference**.
4. Open the function graph.
5. **Get PartyManagerRef** → connect to **ReturnValue**.
6. In the function Details panel, check **Pure** to make it a no-exec getter.

---

## Step 5 — Event BeginPlay

### 5a — Spawn BP_PartyManager

1. Locate **Event BeginPlay**.
2. Drag from execution pin → **Spawn Actor from Class**.
3. **Class** = `BP_PartyManager`.
4. For **Spawn Transform**: right-click → **Make Transform** → leave at
   default (origin, no rotation, scale 1). Connect its output to
   **Spawn Transform**.
5. From the **Return Value** of Spawn Actor → right-click →
   **Promote to Variable** → this creates/sets `PartyManagerRef`.
   
   Or: drag the Return Value to the **Set PartyManagerRef** node manually.

Connect: **Event BeginPlay** → **Spawn Actor** → **Set PartyManagerRef**.

### 5b — (Optional) Log a warning if spawn failed

After **Set PartyManagerRef**, add an **Is Valid** macro check on the new
`PartyManagerRef`:
- **Invalid** exec → **Print String** ("ERROR: PartyManager failed to spawn")
  with **Text Color** = red, **Duration** = 10.

This is purely diagnostic and can be removed for release.

---

## Step 6 — Compile and Save

Compile and save.

---

## Step 7 — Assign game mode in Project Settings

1. Menu bar → **Edit → Project Settings → Project → Maps & Modes**.
2. **Default GameMode** = `BP_RPGGameMode`.

This ensures BP_RPGGameMode is used for every level unless overridden per-level.

If you want to set it only for specific levels instead:
1. In the level editor, menu bar → **Window → World Settings**.
2. Under **Game Mode**, set **GameMode Override** = `BP_RPGGameMode`.

---

## Step 8 — Verify the full startup sequence

When Play is pressed, the order of events is:

1. **BP_RPGGameMode** creates with class defaults → Player Controller class
   is `BP_RPGPlayerController`, Default Pawn = None.
2. **BP_RPGPlayerController** is created by UE automatically.
3. All actors in the level have **BeginPlay** called (including
   **BP_IsometricCamera** if placed in the level).
4. **BP_IsometricCamera BeginPlay**:
   - Calls Set View Target With Blend on Player Controller → takes the view.
   - Calls Enable Input → gets the input component.
   - Adds IMC_Camera mapping context.
   - Casts GameMode → GetPartyManager → caches ref → binds to
     OnCharacterSelected.
5. **BP_RPGGameMode BeginPlay**: spawns PartyManager.
6. **BP_RPGPlayerController BeginPlay**: adds IMC_Camera again (duplicate adds
   are safe — UE deduplicates by priority), caches camera reference.

> ⚠️ BeginPlay ordering between actors in the level and the GameMode is
> not strictly guaranteed in UE5. If BP_IsometricCamera's BeginPlay runs
> before GameMode's and tries to call GetPartyManager, it will return null
> because PartyManager has not been spawned yet. The binding to
> OnCharacterSelected will fail silently.
>
> **Safe fix**: In BP_IsometricCamera BeginPlay, after the GetPartyManager
> cast, add a short **Delay** node (0.1 seconds) before the Bind call, OR
> move the bind logic into a custom function that BP_RPGGameMode calls on the
> camera explicitly after spawning the party manager. The second approach is
> architecturally cleaner.
>
> **Recommended**: In BP_RPGGameMode BeginPlay, after Set PartyManagerRef,
> add these steps:
> 1. **Get All Actors Of Class** → `BP_IsometricCamera` → Get [0].
> 2. Cast to BP_IsometricCamera.
> 3. Call a new function on the camera: **BindToPartyManager** (you will add
>    this function in BP_IsometricCamera) which takes a BP_PartyManager
>    reference and performs the bind. This removes the timing dependency.
>
> See the Addendum at the end of this file for the exact steps to add
> **BindToPartyManager**.

---

## Addendum — BindToPartyManager function (recommended)

### In BP_IsometricCamera, add a new function:

1. Open BP_IsometricCamera → **Functions** → **+** → name
   **`BindToPartyManager`**.
2. Input: `PartyManager` (Object Reference → BP_PartyManager).
3. Graph:
   - **Set PartyManagerRef** = `PartyManager`.
   - **Bind Event to OnCharacterSelected** (drag from PartyManager input →
     search **Bind Event to OnCharacterSelected**).
   - **Event**: connect the **OnCharacterSelectedCallback** custom event
     delegate (same one from Task 1 Step 6e).
4. Remove the GetPartyManager/Bind wiring from BP_IsometricCamera BeginPlay
   (steps 6d and 6e from Task 1). BeginPlay now only handles view target,
   enable input, and add mapping context.

### In BP_RPGGameMode BeginPlay, after Set PartyManagerRef:

5. **Get All Actors Of Class** → class = `BP_IsometricCamera` → **Get [0]**.
6. **Cast to BP_IsometricCamera** → from **As BP_IsometricCamera** →
   call **Bind to Party Manager**.
7. Connect `PartyManagerRef` to the **Party Manager** input of the call.

Connect: **Set PartyManagerRef** → **Get All Actors Of Class** → **Get [0]**
→ **Cast to BP_IsometricCamera** → **Bind to Party Manager**.
