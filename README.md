# Pong

A single-player, Breakout-style take on the classic Pong arcade game, written in C++ with
**SFML 3**. Keep the ball in play with your bat, score a point every time it reaches the top
wall, and don't let it get past you.

The game is based on the *Pong* project from John Horton's *Beginning C++ Game Programming*
(Packt) and **ported to SFML 3**. SFML 3 is a breaking release, so the book's SFML 2 code was
reworked: events are now `std::optional`, rectangles use `position`/`size` vectors,
`intersects` became `findIntersection`, and fonts load with `openFromFile`.

## Features

- **Frame-rate-independent movement.** The bat and ball move by `speed × delta time`, so the game
  plays the same at 30 or 300 FPS.
- **Resolution-independent rendering.** The game runs in a fixed 1920×1080 world, and a custom
  viewport adds letterbox or pillarbox bars when the window is resized, so the aspect ratio is
  always preserved.
- **Object-oriented design.** `Bat` and `Ball` classes own their position, shape, speed and
  movement logic, and `main()` only coordinates them.
- **Collision detection** with axis-aligned bounding boxes (`FloatRect::findIntersection`) between
  the ball and the bat, and between the ball and the walls.
- **A HUD** with live score and lives, in a retro digital font.

## How to play

| Key | Action |
|---|---|
| `←` / `→` | Move the bat |
| `Esc` | Quit |

- The ball bounces off the side walls and the top wall.
- **+1 point** each time the ball hits the top wall.
- **−1 life** each time the ball gets past your bat. It then relaunches from the top center.
- You start with **3 lives**. When they run out, the score and lives reset and a new game begins.

## Requirements

- CMake 3.25 or newer
- A C++23 compiler (Apple Clang 15+, GCC 13+ or MSVC 2022)
- [SFML 3](https://www.sfml-dev.org/download/)

On macOS:
```bash
brew install cmake sfml
```

## Build and run

From the repository root:

```bash
cmake -B build -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build
./build/Pong
```

**Run it from the repository root**, as shown. The font is loaded with the relative path
`fonts/DS-DIGIT.ttf`, so launching from inside `build/` means the HUD text won't appear.

## Project structure

```
ping-pong/
├── CMakeLists.txt
├── source_files/
│   ├── Pong.cpp     # main(): window, view, game loop, collisions, HUD
│   ├── Bat.cpp      # bat movement
│   └── Ball.cpp     # ball movement and rebounds
├── header_files/
│   ├── Bat.h
│   └── Ball.h
└── fonts/
    └── DS-DIGIT.TTF # retro digital font for the HUD
```

## How it works

**Game loop.** Each frame runs in three phases:

1. **Input.** Polls window events (close, resize) and reads the arrow keys and `Esc` in real time.
2. **Update.** `clock.restart()` returns the time since the last frame (`dt`). The bat and ball
   move by `speed × dt`, the HUD string is rebuilt, and collisions are checked.
3. **Draw.** `clear` → draw the HUD, bat and ball → `display`.

**Movement.** `Bat` keeps two flags, `m_MovingLeft` and `m_MovingRight`, which the input phase
sets and clears. `update(dt)` then turns those flags into motion. This keeps input handling
separate from the physics.

**Bouncing.** The ball's velocity is a direction vector multiplied by a speed. Hitting a side wall
flips the x direction, and hitting the top wall or the bat flips the y direction.

**Letterboxing.** When the window is resized, `updateView()` compares the window's aspect ratio
with 16:9 and shrinks the view's viewport on one axis, centering it. That leaves black bars rather
than a stretched picture.

## Possible improvements

- Clamp the bat to the screen edges
- Speed the ball up as the score rises
- Vary the bounce angle depending on where the ball hits the bat
- Add sound effects (SFML Audio is already linked)
- Add a title screen and a high score

## Credits

- Original design: John Horton, *Beginning C++ Game Programming* (Packt Publishing)
- SFML 3 port: Malik Redwood
- Font: DS-Digital by Dusit Supasawat (free for personal use)
- Built with [SFML](https://www.sfml-dev.org/)
