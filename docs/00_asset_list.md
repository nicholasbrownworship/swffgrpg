# Complete Asset Manifest

All assets to create before following the step-by-step setup guides. Create
folders that do not already exist.

---

## Input Assets

| Asset Name | Type | Content Browser Path |
|---|---|---|
| `IA_CameraZoom` | Input Action | `Content/Input/Actions/` |
| `IA_CameraMMB` | Input Action | `Content/Input/Actions/` |
| `IA_CameraRMB` | Input Action | `Content/Input/Actions/` |
| `IA_CameraMouseDelta` | Input Action | `Content/Input/Actions/` |
| `IMC_Camera` | Input Mapping Context | `Content/Input/` |

---

## Blueprint Assets

| Asset Name | Type | Content Browser Path |
|---|---|---|
| `BP_IsometricCamera` | Blueprint Actor | `Content/Camera/` |
| `BP_RPGPlayerController` | Blueprint Class (parent: Player Controller) | `Content/Core/` |
| `BP_PartyManager` | Blueprint Actor | `Content/Core/` |
| `BP_RPGGameMode` | Blueprint Class (parent: Game Mode Base) | `Content/Core/` |

---

## C++ Files

None required for this batch of tasks. GAS base classes come in a later prompt.

---

## Notes

- No level assets are listed. The camera and party manager are handled
  differently: the camera is **placed in the level** by hand; the party
  manager is **spawned at runtime** by BP_RPGGameMode.
- Party member character Blueprints are not part of this task. Placeholder
  instructions assume at least one character Blueprint exists in the level for
  smoke-testing follow mode.
