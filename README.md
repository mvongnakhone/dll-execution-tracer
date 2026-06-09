# DLL Execution Tracer

A step-by-step visual execution tracer for a **doubly linked list** implemented in Python — rendered entirely in the browser as a single HTML file.

## What it does

Steps through 40 execution states showing exactly what Python does as it runs:

- `dll = DoublyLinkedList()`
- `dll.append(1)`, `dll.append(2)`, `dll.append(3)`
- `dll.prepend(0)`

At each step you can see:

| Panel | Contents |
|---|---|
| **Current frame** | Which function is executing and a plain-English description of what's happening |
| **Executing line** | The exact line of source code running right now |
| **Variables** | All local variables in the current call frame |
| **Heap** | Live object state — the list object and every Node, with changed fields highlighted |
| **Driver code** | The top-level script with the active line highlighted |
| **Class definitions** | Full source of `Node` and `DoublyLinkedList` with the active line highlighted |

## Usage

Open `dll_execution_tracer.html` in any modern browser. No server, build step, or dependencies required.

Use **← Prev** / **Next →** to step through execution, or **Reset** to jump back to the beginning.

## Preview

![Tracer screenshot](https://github.com/mvongnakhone/dll-execution-tracer/raw/main/preview.png)

## Structure

Everything lives in a single file:

- **CSS** — dark theme using Fira Code (mono) + Outfit (UI) via Google Fonts
- **JS data** — hardcoded driver lines, class source, and a state-machine that builds all 40 execution snapshots at load time
- **JS renderer** — diffing the previous snapshot against the current one to highlight changed heap fields
