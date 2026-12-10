# Pooltopia: A Java Text Adventure

A command-line adventure game written in Java. You play as a billiards fan in **Pooltopia**, a city where humans and robots play pool together, and you have to break your best friend Rob (a robot who got arrested for being *too good*) out of prison.

Team project for Computer Programming II (Java) at UMBC, Spring 2024. I wrote the security and hallway puzzles, the `Option`, `Password` and `halltiles` classes, and the room descriptions.

## How it plays

You move between six rooms with `n`, `s`, `e`, and `w`. Each room triggers a puzzle the first time you enter it, and failing a puzzle costs you energy and sends you back a room. Run out of energy and Rob stays in prison.

```
Street -> Front Entrance -> Hallway -> Security Room (keycard)
                                    -> Cell (Rob)
                                    -> Courtyard (escape)
```

| Command | What it does |
|---|---|
| `n` `s` `e` `w` | Move between rooms |
| `look` | Describe the current room and its items |
| `take` | Pick up items in the room |
| `apple` | Eat an apple to restore energy |
| `info` | Show your name, energy and inventory |

Puzzles include a guard riddle at the front entrance, a security-room password built from three random trivia questions, a text maze you solve by typing a move sequence, and a tile-jumping escape through the hallway.

## Run it

Requires Java 11 or newer.

```bash
javac *.java
java TextAdventure
```

## How the code is organized

| File | Role |
|---|---|
| `TextAdventure.java` | Entry point and main game loop |
| `Game.java` | Builds the room map, parses commands, tracks puzzle state |
| `Room.java` | A room with its exits (N, S, E, W) and the items inside it |
| `Thing.java` | Base class for anything with a name and description (rooms extend it) |
| `Player.java` | Name, current room, energy and inventory |
| `Puzzle.java` | The puzzle for each room (maze, riddles, keycard logic) |
| `Password.java`, `halltiles.java`, `Option.java` | Standalone prototypes of the password and hallway puzzles |
| `Direction.java` | Constant for a dead end |

Concepts it practices: classes and inheritance (`Room extends Thing`), constructor overloading (`Option`), `ArrayList` collections, `switch`-based command parsing, `Random` for puzzle variety, and game state flags.

## Changelog

- **Dec 2026:** Fixed two compile errors (a missing closing brace in `Game.displayInfo` and a class-name typo in `halltiles.java`) so the project builds cleanly with `javac *.java`. Added this README.
- **Dec 2026:** Corrected the semester and my role description, and removed teammate names from code comments.
