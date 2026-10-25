How the free third-person camera takes over the camera in Castlevania: Lament of Innocence (SLUS-20733), and what it changes in the game while it runs.

## Taking over the camera

- `0x792880` points to the active camera struct (`0x792890` during gameplay). The tool copies that
  struct to free RAM (`0x1F80000`) and points `0x792880` at the copy. It then writes an orbit eye
  and look-at each tick, and the game builds the view from them. Nothing races the game, so there
  is no jitter.
- The orbit pivots on Leon's actor position (`0xB63430`) plus 300 units of head height, because
  the game's follow logic stops while the pointer is redirected.
- **Frame-locked updates:** the tool polls at 240 Hz but only moves the camera when the game's
  frame counter (`0x736370`, +1 per frame) changes, by that many 1/60 s steps. The game draws each
  frame with the last camera written, so a camera moving on wall-clock time between frames made
  Leon jitter on screen. Locked to frames, it stays in step at any emulation speed (slow-motion,
  turbo) and catches up after a missed frame.
- **Map and menus:** `SetActiveCamera` (`0x65C018`) is patched so the game's "back to gameplay
  camera" call selects the free camera directly. The orbit resumes where it was when a menu closes.
- **Cutscenes and doors:** if the pointer moves to another camera (cutscene, event), the tool
  steps aside and takes over again when the gameplay camera returns. Some cutscenes don't switch
  cameras but take over the active one (the tool's copy): they clear its "following Leon" byte
  (`+0x190`) and set a camera mode at `+0x3E0`. While `+0x190` is 0 the tool leaves the camera to
  the cutscene. After a handover or a door, it swings behind Leon.
- **Camera mode:** a non-zero `+0x3E0` makes the game build the eye from the distance, pitch and
  yaw at `+0x18`/`+0x20`/`+0x24` and stop building the view from the eye. Camera structs are
  0x3F0 bytes long, so the tool clears the whole copy when it takes over and holds `+0x3E0` at 0.

## The right stick

- The two loads that fetch rx/ry for `FillPlayerInput` (`0x416438`) are patched to the centred
  value 0x80, and R3 (`0x0400`) is masked out of the held buttons it passes on (`0x4164DC`), so the
  game never sees the right stick or R3.
- The patch is lifted while the map screen, Start menu or shop is open (flag `0x738EAC`), and while L1
  (Orb menu) or L2 (Relic menu) is held. The camera ignores the stick while L1 or L2 is held.
- The real stick and buttons are read from libpad's buffers, which are found by signature at
  startup.

Quitting restores the original instructions and camera pointer. If the tool was killed without
its clean-up, `python tools/restore_game.py` does the same.

## Memory addresses (SLUS-20733)

| Address | Type | Meaning |
|---|---|---|
| `0x792880` | u32 | active camera pointer |
| `0x792890` | 0x1A0 B | gameplay camera struct (`loitools/camera/addrs.py` lists the offsets) |
| `0x1F80000` | 0x3F0 B | free RAM the tool copies the camera struct to |
| camera + `0x190` | u8 | 1 while the camera follows Leon; 0 while a cutscene drives it |
| camera + `0x3E0` | u32 | camera mode; must stay 0 on the free camera |
| `0xB63430` | f32×3 | Leon's position |
| `0xB63474` | f32 | Leon's facing, radians |
| `0x738EAC` | u32 | non-zero while the map screen, Start menu or shop is open |
| `0x736370` | u32 | frame counter, +1 per game frame (60/s) since boot |

| Code | Patch |
|---|---|
| `0x4165B8`, `0x4165D4` | `lbu` of ry / rx → `addiu …, zero, 0x80` (stick centred) |
| `0x4164DC` | `andi a1, s7, 0xffff` → `andi a1, s7, 0xfbff` (R3 masked) |
| `0x65C018` | `SetActiveCamera`, rewritten so camera 0 selects `0x1F80000` |
