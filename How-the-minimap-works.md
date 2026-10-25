How the minimap finds the map, the player and the explored rooms in Castlevania: Lament of Innocence (SLUS-20733).

## The maps

The maps come from the disc's `FILEDATA.BIN`, a chain of packages (magic `0x82734927`) holding
(id, type, offset, size) entries. Each area has a map package with a **room table** (type 16) and
a **map model** (type 14). They're decoded once into `data/gamemap/`.

- **Room table:** one 0x60-byte record per room.
  - `+0x00` game area id
  - `+0x01` room number
  - `+0x02` floor (signed)
  - `+0x08` flags (low bits 2/3 = save/warp room; bit 7 = not drawn on the map, only House of
    Sacred Remains room 0, a round room laid over room 72)
  - `+0x10`–`+0x18` node counts (u16 each) for five node groups, whose ids (4 bytes each)
    follow: `+0x1A` outline, `+0x1E` fill, `+0x22` sub-weapon spots, `+0x26` locked doors,
    `+0x2A` labels (floor-change labels, the "S" start point and a few small marks)
  - `+0x40` room origin and, at `+0x4C`, rotation in radians
  - `+0x50` scale
- **Map model:** PS2 VIF packet data. Each node has a vertex pool (int32 x/y/z, map units ×16)
  and a triangle-strip index list (`index = value/4 − 1`, bit 15 = "don't draw").
- Most areas store the room shapes already placed on the map. Anti-Soul Mysteries Lab stores
  them in room coordinates, and they're placed by origin and rotation.
- A room that spans two floors has **one record per floor**, with the same area id and room
  number: Ghostly Theatre rooms 8 and 16, Garden room 50, and Castle Entrance rooms 0 and 1 (area 6).
  Most are stacked (the same shape and placement on both floors); Castle Entrance room 1 is placed
  differently on each floor. The records carry no height (the origin's y is always 0).

## Map markers

The three icon groups of the room table are drawn on top of the rooms:

- **Sub-weapon spots** are circles (a yellow disc on the minimap). Which sub-weapon lies there is
  game state, not map data, so the minimap shows a generic marker. One node can hold several
  spots (a Pagoda corridor has five).
- **Locked doors** are a keyhole whose colour (the key needed) comes from the map texture. The
  minimap draws a red bar across the corridor instead: centred on the keyhole, as long as it, and
  turned along whichever of the room's axes is narrower there. It's hidden once the room behind
  the door (the nearest other room of the floor) is explored, as the in-game map drops the
  keyhole once the door is open. The skull marking Castle Entrance room 2's sealed boss door is
  stored with the labels (one shape of 71 triangles); it's shown as a locked door too.
- **Floor-change labels** are text plus one arrow triangle between the exit and the text (the
  only triangle sharing no corner with another). The minimap draws just the arrow, purple with a
  white outline, a little bigger and moved slightly past the exit. Nodes without that layout
  (the "S" start point, small marks) are drawn white where they are.

In the maps stored already placed, the icon shapes sit at their final positions. **Anti-Soul
Mysteries Lab** stores them as upright glyphs centred on (0, 0) with no position anywhere (not in
the record or the node headers), so they're placed by rules matched against the in-game map:
spots at positions measured from in-game screenshots (on the corridor walls, likely where the
candelabras are; the room's centre where none was measured), the "S" at the room's centre, a
floor-change arrow on the room's outermost point in its direction (the exit), and the locked
door at the end of its room farthest from the origin.

## The player

Leon's position and facing are read live from his actor. Both are in room coordinates and are
placed on the map with `origin + R(rotation) · local · 1.6`.

- Most rooms are turned by quarter turns, but about 50 aren't: much of the Dark Palace is at 45°,
  and the Pagoda and Castle Entrance have odd angles. The game stores quarter turns rounded
  (1.5708 for π/2), so angles that close to a quarter turn are treated as exact.
- As a safety net, the overlay remembers where you walk in each room. If the record's rotation
  clearly puts you outside the room while another quarter turn clearly fits, it switches to that one.
- **Room changes:** the room number switches about 1.3 s before the position does. The arrow
  holds its last position and facing until the new position arrives.
- **Rooms without a map:** a few rooms aren't in the map data (e.g. the final boss arena, area 5
  room 41); the minimap hides there.

## Rooms on two floors

The minimap shows the floor Leon is on, and switches the moment he goes up or down inside such a
room (stairs, a drop):

1. Take the records whose shape his position falls inside (this tells Castle Entrance room 1's
   floors apart).
2. Among stacked records, go by his height (y is negative up): the lower floor is at y = 0, and
   he's on the upper floor once he's above the room's switch height. The default is −1100: in
   Ghostly Theatre rooms 8 and 16 the lower level measures 0 to −800 and the upper −2200 to
   −3200. The three long spiral staircases (Castle Entrance rooms 0 and 1, B1F/1F and B2F/B1F,
   and Garden room 50, 1F/2F) run from 0 up to about −7600, and the in-game map switches floors
   halfway, so they switch at −3800 (measured between −3630 and −3810). On Castle Entrance room
   1's staircase Leon is inside both records' shapes the whole way, so the height decides there
   too.

No memory value holding the current floor turned up: snapshots on both levels, with the map
screen open and closed, found nothing that follows the floor across rooms. The map screen most
likely works the floor out when it opens.

The floor is shown on the line under the minimap, named like the in-game map: floor 0 = 1F,
1 = 2F, −1 = B1F.

## Explored rooms

The game state holds one 12-byte record per room, area after area; byte +0 is non-zero once the
room is explored. The memory card save uses the same layout.

## Memory addresses (SLUS-20733)

| Address | Type | Meaning |
|---|---|---|
| `0x738E94` | u8 | game area id: 0 HoSR, 1 Anti-Soul Lab, 2 Dark Palace, 3 Garden, 4/6/7 Castle Entrance parts, 5 Pagoda, 8 Theatre |
| `0x738E96` | u8 | room number within the area |
| `0x734E12` | u8 | 1 while the map or pause menu is open (the minimap hides) |
| `0x738EAC` | u32 | non-zero while the map screen, Start menu or shop is open (the minimap hides) |
| `0xB63430` | f32×3 | Leon's position (room coordinates; y is height, negative up); the camera system mirrors it at `0x792A30` |
| `0xB63474` | f32 | Leon's facing, radians (room coordinates); mirrored at `0x792A54` |
| `0x8060B8` | u32 | pointer to the last loaded save copy; the live game state is 0x4690 bytes before it |
| live state + `0xF44` | 12 B × room | per-room records, area after area (74, 55, 57, 65, 10, 49, 6, 10, 58 records; area 4 keeps 10 though its map has rooms 0–3); byte +0 ≠ 0 = explored |

The memory card save (`BASLUS-20733cvps2us`) holds the same per-room records; its slots are
0x21D0 bytes apart.
