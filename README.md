## Simplified Rocket Lab Puzzle (SRLP)

A **Simplified Rocket Lab Puzzle (SRLP)** is an exercise in the subfield of Computer Science known as **Operations Research**, specifically **floorplanning**. It is based on the indie game *Little Rocket Lab*, but differs in two key respects:

* There is no player character.
* There is no cost to place buildings.

An SRLP takes place on a standard two-dimensional coordinate grid.

* All structures are axis-aligned rectangles.
* All structure corners lie on integral coordinate points.

In addition to the building types found on the *Little Rocket Lab* wiki, SRLPs allow the placement of special rectangular structures that produce raw inputs. For simplicity, these structures are assumed to never become exhausted.

Raw-input-producing structures include:

* `stone_deposit`
* `coal_deposit`
* `iron_deposit`
* `copper_deposit`
* `wood_deposit`
* `quartz_deposit`
* `computer_parts_bin`
* `body_of_water`

When a drill is placed with its back directly adjacent to any structure whose name ends in `_deposit`, it emits the corresponding resource onto the tile directly in front of it.

---

## Output Format

For a given desired output, a solution to an SRLP corresponds to a **list of dictionaries**, where each dictionary represents a structure.

For structures that produce components or mine raw materials, an orientation must be specified. Valid orientations are:

* `N` → `(0, 1)`
* `S` → `(0, -1)`
* `E` → `(1, 0)`
* `W` → `(-1, 0)`

### Example

The following layout specifies a factory that, over the first time step, produces a single coal ore at tile `[[1,2],[2,3]]`.

```json
[
  { "type": "coal_deposit", "corners": [[1,0],[2,1]] },
  { "type": "drill", "corners": [[1,1],[2,2]], "orientation": "N" },
  { "type": "small_wind_turbine", "corners": [[2,0],[4,2]] }
]
```

* Structure corners must not be colinear.
* Each dictionary fully specifies the required properties of a structure.

---

## Rules

* The tile where a structure emits an item must be vacant or occupied by a `conveyer_belt`.
* Conveyor belts:

  * Require an orientation.
  * May have any rectangular shape.
  * Shift items one tile per time step in the direction of their orientation.
  * Cannot shift an item onto a non-conveyor tile unless feeding into an intake port of a producing structure.
* Recyclers have their ports to the right of their facing vector.
* Level 2 assemblers and level 2 furnaces have their outtake to the right of their facing vector.
* Chemical plants and synthesizers occupy a `3 × 3` tile footprint, regardless of what the wiki states.

---

## Power

* Wind turbines power the `6 × 6` grid centered on them.
* Wind turbines and level 1 power poles connect if their centers are less than `7.5` units apart.
* Level 2 power poles connect to structures up to `14.5` units away.
* Level 1 power poles power a `7 × 7` grid centered on them.
* Level 2 power poles power an `11 × 11` grid centered on them.
* A building must share at least one tile with the effective powered area of a wind turbine or power pole to receive power.
* Power poles and wind turbines do not connect if a cable crane intervenes between them.

---

## Cable Cranes

* Cable cranes are the only way to retrieve `computer_monitor`s or `computer_tower`s from a `computer_parts_bin`.
* The `computer_parts_bin` functions like the barge in the original game.
* Cable cranes:

  * Must be between 4 and 14 units long, inclusive.
  * Have bases at each end.
  * Require specification of fields `A` and `B`, representing pickup and drop-off tiles.
  * `A` and `B` must lie along the crane’s footprint.
  * `A` and `B` may not be located on the base tiles.

---

## Other Movers

* **Bumpers**

  * Require only an orientation.
* **Splitters** and **Filtering Splitters**

  * Require fields `A` and `B`, which must be adjacent to the splitter.
  * Require a `ratio`, one of:

    * `no_limit`
    * `overflow`
    * `1_in_N`, where `N` ranges from 2 to 10 inclusive
* **Filtering Splitters**

  * Require an `item` field.
  * Require a boolean `does_match` field indicating whether the listed item is picked up.
* **Sorters**

  * Require an `item` field.
  * Require a `does_match` field.
  * Require an `output` field:

    * `A` is to the left of the sorter’s facing vector.
    * `B` is to the right of the sorter’s facing vector.

---

## Recipes

* All recipes for components and buildings are defined on the *Little Rocket Lab* wiki.

Wiki URL:
[https://littlerocketlab.wiki.gg/](https://littlerocketlab.wiki.gg/)

---

## Final Task

* Provide a **JSON layout** that corresponds to a factory producing `<x>`.
* Describe the **process of production**, from raw inputs to final product.
* The output format is flexible, as long as all required properties for each structure are listed.
