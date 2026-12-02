# Treasure hunt – Assignment 2 support files

## Contents
- `treasure_hunt_interfaces/` – `GetClue.srv` (ament_cmake).
- `treasure_hunt/` – oracle node (`ros2 run treasure_hunt oracle`), `config/clues.yaml`
  (the hunt), `config/locations.yaml` (waypoints), `pddl/` (domain + example problems).
- `erl1_files/worlds/treasure_world.sdf` – copy into `erl1/worlds/`.
- `erl1_files/launch/spawn_assignment.launch.py` – replaces the erl1 one: adds `x`, `y`, `yaw`
  spawn arguments and fixes the `/clock` bridge entry.

## The hunt
| Location | Box (ArUco ID) | Clue |
|---|---|---|
| A | aruco_box_1 (1) | There is a clue in C |
| B | aruco_box_2 (2) | Here is the key |
| C | aruco_box_3 (3) | The treasure is in D, but the key is in B |
| D | aruco_box_4 (4) | Treasure (needs the key) |

At the beginning the robot only knows `(target a)`.

## Run
```bash
colcon build --packages-select treasure_hunt_interfaces treasure_hunt erl1
ros2 launch erl1 spawn_assignment.launch.py world:=treasure_world.sdf x:=0.0 y:=-2.0
ros2 launch treasure_hunt oracle.launch.py
ros2 service call /get_clue treasure_hunt_interfaces/srv/GetClue "{marker_id: 3}"
```
(`inner_wall_1` is centred in the origin, so the robot must not be spawned in (0, 0).)

## Mission loop (to be implemented by the students)
1. Try to plan `(treasure_found)`.
2. If no plan exists, set as goal `(clue_read l)` for every known `(target l)` not yet read.
3. `read_clue` calls `/get_clue` and adds the answer to the knowledge base:
   `clue_locations` → `(target l)`; `key_location` → `(key_at l) (target l)`;
   `treasure_location` → `(treasure_at l) (target l)`. Then go back to 1.

Expected sequence: plan 1 = start→A, read (clue in C); plan 2 = A→C, read (treasure in D,
key in B); plan 3 = C→B, pick_key, B→D, claim_treasure.
`pddl/step*.pddl` are the problems at the three steps (tested with a temporal planner).
