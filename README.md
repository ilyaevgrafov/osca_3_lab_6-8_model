# Process Tree Simulator

Browser-only interactive model for ОСиАК laboratory works 6–8, variant 41.

## Run

Open `index.html` in a browser. The page has no build step and no external dependencies.

Alternatively, from this directory run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## What can be explored

- Create Worker processes and watch the tree insertion algorithm.
- Remove nodes and follow the `replacement()` leaf selection, `Reparent`, `Ack`, and `Stop` messages.
- Send `ping`, dictionary `Get`, and dictionary `Set` requests; follow messages down the tree and responses back up.
- Send a simulated `SIGKILL` to a selected Worker and inspect the isolated branch.
- Compare logical IDs with process PIDs, inspect IPC endpoint labels, process states, and each Worker's local dictionary.
- Step through an operation one event at a time or play the timeline automatically.

## Commands

| Command | Meaning |
| --- | --- |
| `create <id>` | Create a Worker |
| `remove <id>` | Remove a Worker |
| `ping <id>` | Check availability |
| `exec <id> <key> <value>` | Set a local dictionary value |
| `exec <id> <key>` | Get a local dictionary value |

Keys follow the alphanumeric restriction in `src/command.cpp).

## Rules modeled

- Insertion compares subtree sizes at each node; it descends into the smaller subtree and chooses the left subtree on a tie.
- Removal chooses a leaf by descending into the larger subtree; it chooses the right subtree on a tie. That leaf is moved into the removed node's position, preserving the leaf Worker's identity and local dictionary.
- When a Worker is killed, its whole branch is detached from the controller's logical tree. The killed process is marked terminated; its descendants remain alive but become unreachable through the controller. Other branches remain routable.
- A reparented Worker sends its acknowledgement through its **new** parent connection.

These rules follow the implementation in `src/tree.cpp`, `src/controller.cpp`, and `src/worker.cpp`.

## Simulation boundary

This is an explanatory frontend, not a process emulator. PIDs and `ipc://` endpoint names are illustrative. It does not execute `fork()`, `execve()`, `kill()`, `waitpid()`, or ZeroMQ operations. Process and message state is simulated entirely in browser memory.
