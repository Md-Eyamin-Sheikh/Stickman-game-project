# 🕹️ Stick Man Races for the Exit — Project Overview

> A Python-based 2D platformer game built with **Tkinter**, where a stick figure character navigates across platforms to reach the exit door.

---

## 📁 Project Structure

```
Stickman-game-project/
│
├── StickMan.py               # Main game source file (311 lines)
│
└── img/                      # All image/sprite assets
    ├── background.gif         # Tiled canvas background
    ├── background.jpg         # Background reference image
    ├── door1.gif              # Exit door sprite
    ├── door2.gif              # Alternate door sprite
    ├── figure-L1.gif          # Walk-left frame 1
    ├── figure-L2.gif          # Walk-left frame 2
    ├── figure-L3.gif          # Walk-left frame 3 (jump)
    ├── figure-R1.gif          # Walk-right frame 1
    ├── figure-R2.gif          # Walk-right frame 2
    ├── figure-R3.gif          # Walk-right frame 3 (jump)
    ├── platform1.gif          # Wide platform (100px)
    ├── platform2.gif          # Medium platform (66px)
    └── platform3.gif          # Narrow platform (32px)
```

---

## 🧱 Class Architecture

| Class | Role |
|---|---|
| `Game` | Initializes window, canvas, background tiling, and runs the main game loop |
| `Coords` | Lightweight bounding-box data structure (x1, y1, x2, y2) |
| `Sprite` | Abstract base class for all game objects |
| `PlatformSprite` | Static platform object that the player can stand on |
| `DoorSprite` | The win-condition exit door; triggers game end on collision |
| `StickFigureSprite` | The player character; handles movement, animation, jumping, and collision |

---

## 🖼️ Assets Overview

| Asset | Description |
|---|---|
| `background.gif` | Tiled across the full 500×500 canvas |
| `platform1.gif` | Large (100px wide) platform |
| `platform2.gif` | Medium (66px wide) platform |
| `platform3.gif` | Small (32px wide) platform |
| `figure-L1/L2/L3.gif` | Left-facing walk & jump animation frames |
| `figure-R1/R2/R3.gif` | Right-facing walk & jump animation frames |
| `door1.gif` | Exit door placed at the top-left area of the canvas |

---

## 🗺️ Platform Layout (Canvas: 500×500)

| Platform | Image | Position (x, y) | Width |
|---|---|---|---|
| platform1 | platform1.gif | (0, 480) | 100px |
| platform2 | platform1.gif | (150, 440) | 100px |
| platform3 | platform1.gif | (300, 400) | 100px |
| platform4 | platform1.gif | (300, 160) | 100px |
| platform5 | platform1.gif | (175, 350) | 66px |
| platform6 | platform2.gif | (50, 300) | 66px |
| platform7 | platform2.gif | (170, 120) | 66px |
| platform8 | platform2.gif | (45, 60) | 66px |
| platform9 | platform2.gif | (170, 250) | 32px |
| platform10 | platform3.gif | (230, 200) | 32px |
| **Door** | door1.gif | **(45, 30)** | 40px |

---

## ⌨️ Controls

| Key | Action |
|---|---|
| `←` Left Arrow | Move character left |
| `→` Right Arrow | Move character right |
| `Space` | Jump |

> **Note:** Directional input only works when the character is grounded (`y == 0`).

---

## ⚙️ Core Mechanics

### Movement
- Horizontal speed: **±2 pixels** per frame
- Vertical (fall/jump): **±4 pixels** per frame
- Jump is initiated by setting `y = -4` and counting `jump_count`
- After 20 frames going up, gravity kicks in (`y = +4`)
- Frame delay: `time.sleep(0.01)` → ~100 FPS target

### Animation
- Frame cycling happens every `0.1 seconds`
- 3-frame walk cycle per direction (`current_image` oscillates 0 → 1 → 2 → 1 → 0...)
- Jump uses the 3rd frame (`index 2`) for both left and right

### Collision Detection
- Uses 4 helper functions: `collided_left()`, `collided_right()`, `collided_top()`, `collided_bottom()`
- Both use `within_x()` / `within_y()` axis-overlap tests for AABB (Axis-Aligned Bounding Box) detection
- If the player collides with a sprite that has `endgame = True` (the `DoorSprite`), the game stops

---

## 🔄 Game Flowchart

```mermaid
flowchart TD
    A([▶ Start Program]) --> B[Initialize Game Window\n500×500 Tkinter Canvas]
    B --> C[Tile Background GIF\nacross Canvas]
    C --> D[Create 10 Platform Sprites\nat fixed positions]
    D --> E[Create Door Sprite\nat top-left 45,30]
    E --> F[Create StickFigureSprite\nBind keyboard events]
    F --> G[[▶ Enter Game Loop\ngame.mainloop]]

    G --> H{game.running\n== True?}
    H -- Yes --> I[Call sprite.move\nfor each sprite]
    H -- No --> Z([🏁 Game Over / Win])

    I --> J[StickFigureSprite.move]
    J --> K[animate — update frame\nbased on direction & time]
    K --> L{Jumping?\ny < 0}

    L -- Yes --> M[Increment jump_count\nif jump_count > 20\nstart falling y=4]
    L -- No --> N{Falling?\ny > 0}
    M --> O[Get current coords\nfrom canvas]
    N -- Yes --> O
    N -- No --> O

    O --> P{Hit canvas\nboundary?}
    P -- Bottom wall --> Q[Stop falling: y = 0]
    P -- Top wall --> R[Reverse: y = 0]
    P -- Left wall --> S[Stop: x = 0]
    P -- Right wall --> T[Stop: x = 0]

    Q & R & S & T --> U[Loop over all sprites\nand check collisions]

    U --> V{Collide Top?}
    V -- Yes --> W[Bounce: y = -y]

    U --> X{Collide Bottom?}
    X -- Yes --> Y[Land on platform\ny = sprite.y1 - co.y2]

    U --> AA{Collide Left/Right?}
    AA -- Yes --> AB{Is sprite\nendgame?}
    AB -- Yes --> Z
    AB -- No --> AC[Stop horizontal: x = 0]

    U --> AD{Still falling\nwith no platform\nbelow?}
    AD -- Yes --> AE[Apply gravity: y = 4]

    W & Y & AC & AE --> AF[canvas.move — apply\ndelta x and y to image]
    AF --> G

    style A fill:#4CAF50,color:#fff,stroke:#388E3C
    style Z fill:#F44336,color:#fff,stroke:#C62828
    style G fill:#1565C0,color:#fff,stroke:#0D47A1
    style H fill:#FFA726,color:#fff,stroke:#E65100
    style AB fill:#AB47BC,color:#fff,stroke:#6A1B9A
```

---

## 🧠 Collision Detection Logic

```mermaid
flowchart LR
    A[co1 bounding box] --> B{within_y overlap?}
    A2[co2 bounding box] --> B
    B -- Yes --> C{Check edge}
    C --> D[collided_left:\nco1.x1 between co2.x1–x2]
    C --> E[collided_right:\nco1.x2 between co2.x1–x2]
    C --> F[collided_top:\nco1.y1 between co2.y1–y2]
    C --> G[collided_bottom:\nco1.y2 + dy >= co2.y1]
    B -- No --> H[No collision]
```

---

## 🏗️ Class Hierarchy

```mermaid
classDiagram
    class Sprite {
        +game: Game
        +endgame: bool
        +coordinates: Coords
        +move()
        +coords() Coords
    }

    class PlatformSprite {
        +photo_image: PhotoImage
        +image: canvas_item
        +coordinates: Coords
    }

    class DoorSprite {
        +photo_image: PhotoImage
        +image: canvas_item
        +endgame = True
    }

    class StickFigureSprite {
        +images_left: list
        +images_right: list
        +x: int
        +y: int
        +jump_count: int
        +current_image: int
        +turn_left()
        +turn_right()
        +jump()
        +animate()
        +coords() Coords
        +move()
        +end()
    }

    class Game {
        +tk: Tk
        +canvas: Canvas
        +sprites: list
        +running: bool
        +mainloop()
    }

    class Coords {
        +x1: float
        +y1: float
        +x2: float
        +y2: float
    }

    Sprite <|-- PlatformSprite
    Sprite <|-- DoorSprite
    Sprite <|-- StickFigureSprite
    Game "1" --> "many" Sprite : manages
    Sprite --> Coords : uses
```

---

## 🚀 How to Run

**Requirements:**
- Python 3.x
- Tkinter (bundled with standard Python on most platforms)

```bash
# Navigate to project folder
cd Stickman-game-project

# Run the game
python StickMan.py
```

---

## 🎯 Win Condition

The player wins (game stops) when the **StickFigure** collides with the **DoorSprite** (at position `45, 30` near the top-left corner) either from the left or right side. This sets `game.running = False`, halting the game loop.

---

## 📝 Notes & Possible Improvements

| Area | Current State | Potential Improvement |
|---|---|---|
| Win Screen | Game just stops | Add a "You Win!" message or animation |
| Lives / Lose State | No fall-off detection | Add death zone at canvas bottom |
| Sound | None | Add Pygame mixer for sound effects |
| Score / Timer | None | Track time-to-complete and display score |
| Multiple Levels | Single static level | Add level loading system |
| Enemy Sprites | None | Add patrolling enemies |
| Responsive Canvas | Fixed 500×500 | Make canvas dynamically resizable |
