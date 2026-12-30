# CodeCraft build plan

*Working title. Last updated December 29, 2026. Status: planning, no code yet.*

## The idea

Import a source file and the server builds it as a working machine. When a player loads in, the machine is already there, ready to explore and trace. Each statement becomes a block, tracks show the order the code runs in, and values visibly move through the machine as it runs.

The machine comes first. Later, a whole repo becomes a city where each file is a building, and the machine is what you find inside.

## First target

The first version is done when this program works in the game:

```python
x = input()
if x == "1":
    print("hello world")
else:
    print("no hello")
```

```text
[Input: x] ──> [Gate: x == "1"?] ──true───> [Print: "hello world"]
                      │
                      └────────────false──> [Print: "no hello"]
```

1. The file is imported and the server builds the machine. No player needs to be online.
2. A player loads in and finds the finished machine. They enter `1` at the input block and start it.
3. A glowing item labeled `x = "1"` travels to the gate.
4. The true path lights up and the screen shows `hello world`.
5. Any other input takes the false path and shows `no hello`.
6. Looking at a block shows the line of code it came from.

## Blocks

| Code | In the game |
|---|---|
| Input | Lever or keypad block |
| Variable | Chest-like block showing its current value |
| Math or comparison | Processor block showing the expression and its result |
| `if` / `else` | Gate that splits the track |
| Loop | Track that circles back, with a counter |
| Function call | Doorway into another room |
| `print` | Display screen |
| Unsupported code | Plain "sealed" block showing the source line |

These are our own blocks, styled to feel like redstone. The mod does not depend on Create or any other content mod.

**Order and data are different things.** Tracks show the order in which code runs. The moving item shows the value being used at that moment, and variable blocks update when a value is stored. Drawing a line for every use of every variable would get tangled quickly, so those lines appear only when the player looks at a variable.

## How it works

```text
source file → parser → program tree → flowchart → layout → blocks in the world
                                          │
                                          └→ interpreter → step events → animation
```

1. **Parser:** turns the file into a tree of statements, keeping line numbers.
2. **Flowchart:** turns the tree into connected steps. Every step has an ID.
3. **Layout:** gives each step a position and routes the tracks between them.
4. **Builder:** the server places the blocks, a limited number per tick, whether or not anyone is online.
5. **Interpreter:** runs the flowchart one step at a time and reports what happened, such as "step 2 took the true path".
6. **Animation:** lights up blocks and moves items based on those reports.

Everything except the builder and animation is plain Java with no Minecraft code. That makes it quick to test and limits what breaks when Minecraft updates.

### Why not real redstone?

Even comparing two pieces of text takes a huge redstone build. Running the code in our own interpreter keeps machines small and lets players pause, step and change speed.

### Why not run the real program?

An imported file could do anything to the computer running it. Our interpreter only understands the features we add, so it has no way to touch files, networks or other programs.

## Supported code

The first language is a small part of Python.

| Stage | Features |
|---|---|
| First | Text, whole numbers, variables, `input`, `print`, comparisons, `if` / `elif` / `else` |
| Next | Math, `int()`, `str()`, true/false values, `and` / `or` / `not`, `while`, `for` with `range` |
| Then | Simple functions, `return`, lists |
| Not planned for 0.1 | Imports, classes, files, networking, exceptions, async |

- Files that use unsupported features still show their structure, but they cannot be run. The player is told which lines are the reason.
- Supported features should behave as they do in real Python. For example, `input()` always returns text, so `x == 1` is false when the player enters `1`.

## Importing a file

1. **Import:** put the file in the server's `codecraft/imports` folder, or run `/codecraft import <file>` from the server console or in the game. Files in the folder are picked up when the server starts.
2. **Build:** the server parses the file and builds the machine in the background.
3. **Save:** the machine is marked ready and saved with the world, so it is not rebuilt on every restart.
4. **Load in:** players arrive in front of the finished machine. If it is still building, they see its progress and are told when it is ready.

Machines are built in a separate, empty CodeCraft world, so they never damage a survival world or someone's builds. With several machines, players arrive at a small lobby that lists them.

Single-player works the same way, because Minecraft runs a server inside the game. The build starts when the world opens.

## Exploring a machine

- **Trace:** follow a value from where it is created to everywhere it is used, with its path highlighted
- **Controls:** run, pause, step, reset and speed
- **Inspect:** look at a block to see its source line and current values
- **Read:** right-click a block to open the full file at that line
- **Remove:** `/codecraft remove <file>` deletes the machine

## Milestones

Each milestone ends with something that can be tried or tested.

### 0. Setup
- Fabric project that builds and launches, with automatic builds and tests on GitHub.
- Test that the parser library loads inside a mod.

### 1. The program runs, outside Minecraft
- Parser, flowchart and interpreter for the first target.
- **Done when:** tests show both outputs and the correct sequence of steps.

### 2. The first machine
- Input, gate, track and print blocks, plus layout.
- Import from the folder or a command, with the server building in the CodeCraft world.
- Save the finished machine, and bring players to it when they load in.
- Run, step and reset controls, with blocks lighting up and an item moving.
- **Done when:** a file imported with nobody online is a finished, working machine when a player joins, and it is still there after a restart. The same works in single-player.

### 3. Useful programs
- Variables, math and loops, then functions as rooms.
- Value tracing, pause, speed control and the code viewer.
- **Done when:** a set of example programs gives the same output as real Python.

### 4. Ready for other people
- Permissions, limits, the machine lobby, and safe removal.
- Clear messages for unsupported code.
- **Done when:** several players can watch one machine run together, and a restart during a build does not leave a broken machine.

### 5. Release 0.1
- Docs, example programs, demo video, license, and downloads on Modrinth and GitHub.

### 6. The city
- Import a folder: folders become districts, files become buildings, and machines go inside.
- The server builds the city on import. Machines inside are built in the background, most important files first, so large repos stay manageable.
- Test with 500, 5,000 and 20,000 files.
- Add signs, `/codecraft goto <file>` and a map.

### Later ideas
- Import from GitHub.
- More languages.
- Rebuild when a file changes.
- Git history, imports drawn between buildings, and an AI tour guide.

## Open-source requirements

### Stability
- Unit tests for the parser, flowchart, layout and interpreter, plus in-game tests.
- A broken or strange file must never crash the game or server.

### Large files and repos
- Parse and plan the layout in the background, then place blocks gradually.
- Set a maximum machine size and warn before building something too large.
- For folders, skip `.git`, dependencies, build output and binary files.

### Multiplayer
- The server parses the file, builds and runs the machine, and keeps its state. Players' games handle the visuals.
- Proposed for 0.1: machines show files stored on the server, not on each player's computer.

### Security
- Only server admins and permitted players can import, and only from approved folders.
- Reading source code has its own permission.
- Never follow links outside an approved folder, and skip secrets such as `.env`.
- Limit steps, call depth, text length and list size, so an endless loop cannot freeze the server.

### Packaging
- One mod jar with everything it needs, for Windows, Mac and Linux.

## Tech choices

| Part | Choice |
|---|---|
| Minecraft | Java Edition 26.4.1, supporting one version at a time |
| Mod loader | Fabric, with Fabric API |
| Java | 25, required by this Minecraft version |
| Parser | `tree-sitter-ng`, if it passes the milestone 0 test |
| Parser fallback | A small handwritten Python parser |
| Interpreter | Our own, in Java |

`tree-sitter-ng` uses native code, which may be awkward to package in a mod. The parser sits behind a small interface so it can be replaced without changing anything else.

## Main risks

| Risk | Plan |
|---|---|
| Machines become unreadable as files grow | One room per function, a size limit, and data lines only on request |
| Our interpreter disagrees with real Python | Compare outputs for every example program |
| The parser is hard to package | Test it first and keep the fallback ready |
| Minecraft updates break the mod | Keep Minecraft code separate from everything else |
| The project grows too large | Release single-file machines before starting the city |

## Open decisions

- **Where machines live:** a separate CodeCraft world is proposed, rather than building in the main world.
- **Name:** other Minecraft projects already use "CodeCraft", so a more distinctive name is needed before release.
- **License:** MIT is suggested but not yet chosen.
- **Multiplayer files:** confirm that 0.1 shows only the server's files.
- **Editing:** read-only for now. Changing code by moving blocks is a possible later feature.
