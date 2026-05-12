# Level Setup and Editor Configuration

Complete this after all Blueprint assets have been compiled and saved.

---

## Step 1 — Assign game mode globally

1. **Edit → Project Settings → Project → Maps & Modes**.
2. **Default GameMode** = `BP_RPGGameMode`.
3. Close Project Settings.

---

## Step 2 — Place BP_IsometricCamera in the level

1. Content Browser → `Content/Camera` → drag **BP_IsometricCamera** into the
   level viewport.
2. In the World Outliner, select it. In Details → Transform, set:
   - Location: `(0, 0, 0)` — the focus starts at the world origin.
   - Rotation: `(0, 0, 0)`.
   The actor's Z position does not affect camera height; height is determined
   by the spring arm length and pitch.
3. Do NOT add a Camera Actor separately. BP_IsometricCamera IS the camera.

---

## Step 3 — Verify level has no default player start conflicts

In a blank project there may be a **Player Start** actor in the level. Because
**Default Pawn Class** is set to None in BP_RPGGameMode, UE will not spawn a
pawn at the Player Start. The actor can remain in the level without harm, but
you can delete it for cleanliness.

---

## Step 4 — Test play-in-editor

1. Press **Play** (keyboard: Alt+P or the Play button in the toolbar).
2. The viewport should immediately snap to the isometric view — camera is
   looking down at roughly 60 degrees.
3. Move the mouse to the edge of the viewport. The view should pan.
4. Scroll the mouse wheel. The view should zoom in and out.
5. Hold the middle mouse button and drag. The view should pan.
6. Hold the right mouse button and drag left/right. The view should orbit.

### Troubleshooting checklist

| Symptom | Likely cause |
|---|---|
| View does not change to isometric | BP_IsometricCamera BeginPlay did not run Set View Target; check the camera is placed in the level and not just in the content browser |
| Edge scroll does not work | Enhanced Input Mapping Context not added; verify IMC_Camera is assigned and the project uses EnhancedInputComponent |
| Scroll zoom does nothing | IA_CameraZoom not bound to Mouse Wheel Axis in IMC_Camera; re-open the IMC and check |
| Middle mouse does not pan | bMMBDown is never set; verify IA_CameraMMB Started/Completed events are wired in BP_RPGPlayerController |
| Mouse capture issues (right-click exits play mode) | In Play settings (dropdown next to Play button → Advanced Settings), set **Mouse Control Mode** to **Lock Mouse Always** or **Capture Permanently** while testing |

---

## Step 5 — Test character follow mode (once a character exists)

This step requires at least one Blueprint character placed in the level that
extends the Engine `Character` class.

1. In the level, select the character actor.
2. In its BeginPlay, add: **Get Game Mode → Cast to BP_RPGGameMode →
   Get Party Manager → Cast to BP_PartyManager → Register Character** (pass
   self as the Character parameter).
3. Immediately after Register Character: **Get Party Manager →
   Select Character** (pass self).
4. Play. The camera should follow the character.
5. Move the mouse to a screen edge. The camera should pan away and
   bFollowingCharacter should become false (use **Print String** to debug
   the value if needed).

---

## Summary of all created assets

```
Content/
├── Camera/
│   └── BP_IsometricCamera          (Blueprint Actor — place one in each level)
├── Core/
│   ├── BP_RPGGameMode              (Blueprint GameMode — set in Project Settings)
│   ├── BP_RPGPlayerController      (Blueprint PlayerController — assigned by GameMode)
│   └── BP_PartyManager             (Blueprint Actor — spawned by GameMode at runtime)
└── Input/
    ├── IMC_Camera                  (Input Mapping Context)
    └── Actions/
        ├── IA_CameraZoom           (Input Action, Axis1D)
        ├── IA_CameraMMB            (Input Action, Digital bool)
        ├── IA_CameraRMB            (Input Action, Digital bool)
        └── IA_CameraMouseDelta     (Input Action, Axis2D)
```

---

## What comes next

- GAS C++ base classes (separate prompt): will add attribute sets and ability
  system components. BP_PartyManager's `SelectedCharacter` type can be
  narrowed to your GAS character base class at that point.
- Turn system: BP_PartyManager already holds the party array and selection;
  the turn manager will reference it.
- Character click-to-move: the character Blueprint will call
  `BP_PartyManager → SelectCharacter` on click, which triggers the camera
  follow via the dispatcher.
