# Task 2 — BP_PartyManager

BP_PartyManager is a persistent runtime Actor spawned by BP_RPGGameMode. It
owns the party array, tracks the selected character, and broadcasts an event
dispatcher when selection changes.

---

## Step 1 — Create the asset

1. Navigate to `Content/Core`.
2. Right-click → **Blueprint Class** → parent class **Actor**.
3. Name it **`BP_PartyManager`** and open it.

---

## Step 2 — Add Variables

| Variable Name | Type | Default | Instance Editable | Description |
|---|---|---|---|---|
| `PartyMembers` | Array of Character Object References | empty | No | Active party (max 4) |
| `SelectedCharacter` | Character Object Reference | none | No | Currently active member |

For **PartyMembers** type:
- Click the variable type picker → search **Character** → select **Character**
  from the Engine (under `Engine / Character`) → click the array icon (the
  icon to the right of the type name) to make it an Array.

For **SelectedCharacter**:
- Same type picker → **Character** → leave as a single Object Reference (not
  an array).

---

## Step 3 — Add Event Dispatcher

1. In the **My Blueprint** panel, find the **Event Dispatchers** section →
   click **+**.
2. Name it **`OnCharacterSelected`**.
3. Click the dispatcher in the list to select it. In the **Details** panel on
   the right, click **+** next to **Inputs** to add a parameter:
   - Name: `SelectedCharacter`
   - Type: **Character Object Reference**

---

## Step 4 — Function: RegisterCharacter

1. In the **My Blueprint** panel → **Functions** → click **+**.
2. Name it **`RegisterCharacter`**.
3. In the function Details panel, add an Input:
   - Name: `Character`
   - Type: **Character Object Reference**
4. Open the function graph.

### Logic:

1. **Get PartyMembers** (the array variable) → **Length** → **<** compare to
   `4` → connect to a **Branch**.
2. If not connected to an input yet, wire the function entry node execution
   pin to the **Branch**.
3. **True** branch → **Add (PartyMembers, Character)** → this is the **Add**
   node for arrays. Drag from `PartyMembers` array variable → search **Add**
   → select the array Add (not math Add). Connect `Character` to the item pin.
4. The **False** branch can end without action (party is full).

Final chain: **Entry** → **Branch** (Condition: Len < 4) → **True → Add to
PartyMembers**.

---

## Step 5 — Function: SelectCharacter

1. Add a new function → name **`SelectCharacter`**.
2. Input parameter: `Character` (Character Object Reference).
3. Open the function graph.

### Logic:

1. **Entry** → **Set SelectedCharacter** = the `Character` parameter.
2. After **Set SelectedCharacter** → **Call OnCharacterSelected** dispatcher.
   - From the `PartyManager` self reference (the function is on self), right-
     click → search **Call OnCharacterSelected** → select it.
   - The node will have a **SelectedCharacter** input pin matching the
     dispatcher's parameter. Connect the `Character` function parameter to it.

   > Note: to call a dispatcher from within its own Blueprint, right-click in
   > the event graph and search the dispatcher name prefixed with "Call" — it
   > will appear as **Call OnCharacterSelected**.

Full chain: **Entry** → **Set SelectedCharacter** → **Call OnCharacterSelected**.

---

## Step 6 — Function: GetSelectedCharacter

1. Add a new function → name **`GetSelectedCharacter`**.
2. No input parameters.
3. Add an **Output** parameter: name `ReturnValue`, type **Character Object
   Reference**.
4. Open the function graph.
5. **Get SelectedCharacter** → connect to the **ReturnValue** output pin.

This is a pure getter with no side effects. In the Details panel for this
function, you can check **Pure** to make it a pure function node (no execution
pin). This is optional but cleaner at call sites.

---

## Step 7 — Event BeginPlay

BP_PartyManager does not need complex BeginPlay logic for this task. Leave the
Event BeginPlay node with no connections unless you add self-registration later.

---

## Step 8 — Compile and Save

Compile and save. The `OnCharacterSelected` dispatcher will be referenced by
both BP_RPGGameMode (Task 3) and BP_IsometricCamera (Task 1).

---

## Architecture notes

- **PartyMembers** intentionally uses the Engine `Character` class as the
  array element type so any character Blueprint (which should extend Character)
  can be registered without a custom cast. When your character Blueprint is
  created, you can change this type to your specific character class for
  stronger typing.
- The party manager does not directly talk to BP_IsometricCamera. The camera
  binds to **OnCharacterSelected** at its own BeginPlay and handles follow mode
  independently. This avoids a circular reference.
- **SelectCharacter** does not validate whether the passed character is already
  in PartyMembers. If you want that guard, add an **Array Contains** check
  before Set SelectedCharacter.
