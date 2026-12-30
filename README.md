# CodeCraft

**See your code run as a machine in Minecraft.**

CodeCraft will be an open-source Minecraft mod that turns a source file into a working machine. The server builds the machine when a file is imported, so it's ready when you load in. Each statement becomes a block, tracks show the order the code runs in, and you can trace how data flows through it.

> **Status: planning.** There is nothing to install yet, and "CodeCraft" is a working title. See the [build plan](PLAN.md).

## Example

Take this small Python program:

```python
x = input()
if x == "1":
    print("hello world")
else:
    print("no hello")
```

Import it, and the server will build something like this:

```text
[Input: x] ──> [Gate: x == "1"?] ──true───> [Print: "hello world"]
                      │
                      └────────────false──> [Print: "no hello"]
```

Load into the world and the machine is waiting for you. Enter `1` and start it. A glowing item carries the value to the gate, the true path lights up, and the screen shows `hello world`. Enter anything else and it takes the other path.

## What you'll be able to do

- **Import** a source file and have the server build its machine, even with nobody online.
- **Load in** and find the finished machine.
- **Trace** a value from where it's created to everywhere it's used.
- **Run** it, pause it, slow it down, or go one step at a time.
- **Inspect** any block to see its line of code and current values.
- **Read** the full source file in the game.
- **Explore together** on a multiplayer server.

After the first release, the plan is to import whole repos as cities. Folders will become districts, files will become buildings, and each supported file's machine will be inside.

## What it won't do

- **Run every program.** The first release will support a small part of Python: variables, math, `if`, loops, `print` and simple functions. Other files will show their structure but won't run.
- **Run your files directly.** The mod will use its own small interpreter, so imported code can't touch your files or network.
- **Use real redstone.** The blocks will feel like redstone, but the mod will control them, which keeps machines small and readable.

## Planned setup

- Minecraft Java Edition 26.4.1
- Fabric Loader and Fabric API
- Java 25

## Roadmap

1. Run the example program in tests, outside Minecraft.
2. Have the server build it as a machine, ready when a player loads in.
3. Add variables, math, loops and functions.
4. Add multiplayer permissions and limits.
5. Release version 0.1.
6. Turn whole repos into cities.

The [build plan](PLAN.md) covers the design, milestones and open decisions.

## License

Not chosen yet. A license will be added before the first release.
