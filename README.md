# Skybound Keys

Skybound Keys is a side-scrolling action game built in C++ with OpenGL for
COMP 2501. Collect all three keys before the 60-second timer expires while
dodging and fighting enemies. The HUD shows health, time, and keys collected.

## Controls

| Input | Action |
| --- | --- |
| Arrow keys | Apply thrust relative to the player's rotation |
| Q and E | Rotate |
| W | Jump, with A or D to add lateral force |
| Space | Shoot |
| P | Switch forms after picking up the dog upgrade |
| Esc | Quit |

The dog upgrade unlocks an alternate weapon. Collect five flasks for temporary
invincibility. A wolf, fog cloud, and robot use different pursuit, movement,
and attack behaviors. Collisions, scrolling textures, and particle effects
are implemented in the game.

## Build

Install CMake 3.18 or later, a C++ compiler, and the OpenGL, GLEW, GLFW, GLM,
and SOIL development libraries. If the course dependencies are in a separate
directory, set `COMP2501_LIBRARY_PATH` to its location before configuring.
The CMake file uses its `include` directory and searches its `lib` directory
for the Windows libraries.

```sh
cmake -S . -B build
cmake --build build
```

Launch the generated `Assignment1` executable from the build output. The
Windows Debug executable uses the `Assignment1_d` target filename. Keep this
checkout in place because CMake configures the asset path to the source tree.

Created by Minjun Kang and Amanda Lee.
