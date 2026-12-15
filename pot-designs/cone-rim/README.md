# Cone rim: change summary

Branch: `cone-rim`
File changed: `pot-designs/ParameterizedPotDesigns.scad`
Compared with `main`, the change adds 72 lines (5 of them blank) and removes none.

Written by Aidan Parente, with help from Claude (AI). Every line Claude wrote has a comment above it that says so and gives the line numbers it covers. Nothing else in the file was changed, and no one's comments were edited.

![Cross-sections](triangle_rim_cross_sections.png)

*Black is the pot and red is the lid. The top row shows the whole pot, the bottom row is a close-up of the rim.*

---

## 1. The request

Rob asked us to replace the round bead where the lid meets the pot with a **45 degree cone**. A cone centers the lid on its own, so the fit still works when parts come out a little off size. He also wanted the lid and pot to **touch**, so the CFD headspace stays closed, and the outside of the lid to be **flush** with the outside of the pot, so the flow doesn't separate at a step.

## 2. Jahnavi's version (log of `github_final.scad`)

Jahnavi made the first pass at the 45 degree rim. Her file changed the following.

**`potInterface` (the pot's rim bead)**
- The round bead, which was a revolved circle with a cylinder cut away, is replaced by a revolved **4-point polygon**.
- The polygon is placed at the inner radius `ri` and rotated by `-incline` before it is revolved, which tilts it to 45 degrees.
- The polygon's points are `[0,0]`, `[ro-ri,0]`, `[(ro-ri)*0.5, rim_bead_radius]` and `[0, rim_bead_radius]`. The base is one wall thickness wide and the top is half that, so it tapers.
- New arguments: `incline = 45`, and `rim_bead_radius` now defaults to 1 and sets the polygon's height.

**`lidInterface` (the lid's matching ring)**
- Uses the same revolved, tilted 4-point polygon as the pot.
- Arguments have defaults: `ri = 4`, `ro = 5`, `incline = 45`, `rim_bead_radius = 1`, `$fn = 64`.
- She added four comment lines explaining each step: define the polygon, move it out to `ri`, rotate it by `-incline`, and revolve it 360 degrees.

**Test call**
- `lidInterface(ri = 4, ro = 5);` at the top level of the file, so the new ring shows up on its own in the preview.

**`roundBottomOutside`**
- Added `translate([0,0,-0.6])`, which moves the outer shell of the round-bottom pot down 0.6 mm, likely to line it up with the new rim.

**Wavy pot**
- The `potInterface` call in the wavy-pot section was updated to the new arguments (`rim_bead_radius = 1, incline = 45`).

**Whitespace**
- Blank lines were added or removed in about ten places. Nothing else changed.

Jahnavi's version set the approach the final design keeps: draw the rim as a 2D polygon, tilt it to 45 degrees, and revolve it with `rotate_extrude`. The final code makes the pot and lid two different, matching shapes, and wires them into each pot and lid type.

## 3. How we built it with Claude

Aidan used Claude, an AI assistant, as a helper throughout. Aidan made the design decisions and reviewed every change.

1. **Learning the code (Dec 9-10).** Claude walked Aidan through the repo and the OpenSCAD file and wrote a short OpenSCAD crash course and a map of the code. It also proposed a plan: a `rim_style` switch, and new cone modules for the pot and the lid.
2. **Reading Jahnavi's file (Dec 12).** Claude compared her file line by line with `main` and listed each change. That list is the log in section 2. We built on her file instead of starting over.
3. **First cone version (Dec 12-13).**
   - Aidan added the `rim_style` switch at the top of the file (`"cone"` or `"bead"`), so the original bead is one line away.
   - Claude wrote `potConeSeat`, `lidConeSeat` and `coneLid`, and the `if (rim_style == ...)` lines where they are used: round-bottom, flat-bottom and Erlenmeyer pots, and the Ivan and Erlenmeyer conical lids. The wavy and floating lids stay on the bead.
   - We set three rules for every edit: touch only the rim and lid interface, keep all existing code and every author's comments, and label every line Claude wrote.
4. **Simplifying to a triangle (Dec 14).** The first version worked, but the profile was complicated. It had a lip on top of the pot wall, and the lid was not the same thickness everywhere. Aidan sketched a simpler shape: a straight wall, a triangle in place of the bead, and a lid of even thickness. Claude rebuilt the two seat modules to match.
5. **Review rounds (Dec 14).** For each round Claude rendered cross-sections of all three pot types, and Aidan checked them.
   - The Erlenmeyer pot had a small pocket under the triangle that would trap food. Fixed by having the triangle's underside meet the sloped wall.
   - The sketch showed a gap between the lid and the pot. We kept them touching for CFD.
   - The lid's outer edge sat slightly inside the pot's outer edge. Fixed, so the two are now flush.
6. **Cleanup (Dec 14).** We removed the parameters that were no longer needed (`rim_seat_thick` and a lid-gap setting) and kept the code as short as it could be. This went up as pull request #15.
7. **Rob's review (Dec 15).** Rob asked us to remove the flat ledge on the lid, so the metal contact is always on the cone. Otherwise a lid that comes out slightly small would rest on the flat ledge instead of the cone. We followed his sketch: the lid's 45 degree face now runs straight out to its outer edge.
   - That left a small triangular notch between the lid and the top of the pot wall. To keep the outside smooth from the pot wall up onto the lid, so the flow doesn't separate, Aidan had us extend the pot's outer wall up to fill it. The cone now runs from the outer edge of the pot all the way to the tip.
   - The lid is now drawn as a single profile, so `lidConeSeat` was folded into `coneLid` and the code is shorter.

## 4. The final design

**Pot.** The wall goes straight up, with no lip. At the top there is a triangular ring:
- The top face slopes down and inward at 45 degrees, from the outside edge of the wall to the tip. This is the cone, and it is the only surface the lid touches.
- The underside slopes back out to the wall, also at 45 degrees.
- The tip points toward the center of the pot.

**Lid.** The lid is the same thickness as the pot wall everywhere, with no flat ledge. Its underside follows the cone from the pot's outer edge down to the tip, then becomes a flat plate level with the tip. Its outer surface starts exactly at the pot's outer edge, so the outside is smooth from the pot wall onto the lid.

**Parameters** (near the top of the file):

| Parameter | Default | Meaning |
|---|---|---|
| `rim_cone_angle` | 45 | Angle of the cone face |
| `rim_cone_run` | 2 × wall | How far the tip sticks in past the inner wall. This is also how far off-center the lid can be and still slide into place. |

**Modules:**

| Module | What it does |
|---|---|
| `potConeSeat(ri, ro, k)` | Draws the triangle. `k` is the wall's slope, used only for the Erlenmeyer pot, so the underside meets a sloped wall cleanly. |
| `coneLid(inner_rad, h)` | Draws the whole lid (cone seat, plate and conical wall) as one even-thickness profile. |

## 5. Checks

- **Rob's request.** The seat is a pure 45 degree cone, and the lid touches the pot only on that cone, with no ledge. The lid touches with no overlap and no gap, which we checked by intersecting the meshes on all three pot types. The outside of the lid meets the outside of the pot with no step (within 0.03 mm). The bead still works with `rim_style = "bead"`.
- **Manufacturing.** Both triangle faces are 45 degrees, so the pot and the lid both 3D print without supports. In sheet metal, the triangle is an inward folded hem, which is a normal pressing or spinning step and also folds the raw cut edge away. A cast pot can have it as a solid ring.
- **Safety.** The top outer edge of the pot is now a 45 degree corner where the wall meets the cone, so a real pot should have that edge slightly rounded (a hem's bend radius does this naturally). The lid covers that edge when it's on. The tip is a 90 degree corner, not an acute one. There is no pocket for food to collect in. The lid centers itself and can't slide off sideways, but it still lifts freely, so steam can escape. One caveat: in sheet metal, the hem has to be closed or seamed so it doesn't trap water.
- **Compiles.** OpenSCAD 2021.01 renders the round-bottom, flat-bottom and Erlenmeyer pots and their cone lids with no warnings, and each is one watertight solid. The file also compiles with `rim_style = "bead"`.

## Not in this change

Rob's angled handles, with the grip above the center of gravity, are a separate task.
