# R-Type Wiki

Welcome to the **R-Type** wiki: a multiplayer R-Type written in C++20, built on a reusable in-house engine based on an Entity-Component-System (ECS).

Every page exists in **English** and **French** (pages ending in `FR`).

---

## Getting started

| Page | What you will find |
|---|---|
| [Project overview](Project-Overview) | Features, architecture, requirements, build, install, usage, tests, development tools, contributing, troubleshooting |
| [Game making guide](Game-Making-Guide) ([FR](Game-Making-Guide-FR)) | Create a game on top of the engine: folder, CMake, window, sprites, input, sound, system order, do's and don'ts |
| [Running a game](Running-a-Game) ([FR](Running-a-Game-FR)) | Run a game with the `game` executable: `config.conf`, modules, folder, debug mode, do's and don'ts, errors and fixes |
| [Lua scripting guide](Lua-Scripting-Guide) ([FR](Lua-Scripting-Guide-FR)) | Write a game's content in Lua: entities, components, systems, views, the frame, errors; exposing a component or a system to Lua |

## The engine

| Page | What you will find |
|---|---|
| [ECS guide](ECS-Guide) ([FR](ECS-Guide-FR)) | Entities, components, systems, views, the frame, errors, pitfalls, recipes, API cheat sheet |
| [ECS design notes](ECS-Design-Notes) ([FR](ECS-Design-Notes-FR)) | Why the ECS is built the way it is |
| [Extending the engine](Extending-the-Engine) ([FR](Extending-the-Engine-FR)) | Add a component, a system, a module, a `gm:` function or a `config.conf` setting, and make them usable from Lua |
| [Accessibility](Accessibility) ([FR](Accessibility-FR)) | What the engine offers for accessibility (rebinding, keyboard layouts, input, text, tint), why it helps and who for |

## The network

| Page | What you will find |
|---|---|
| [Network protocol](Network-Protocol) | The RFC-style specification of the protocol: UDP datagrams between clients and servers, session layer, game, lobby and account messages, TCP master-instance link |

## Comparative studies

Each study answers a "why X rather than Y?" question with explicit criteria, sourced data and a weighted comparison grid. Method and index: [Comparative studies](Comparative-Studies) ([FR](Comparative-Studies-FR)).

| # | Question | Choice |
|---|---|---|
| 01 | [Why Windows and Linux?](Study-01-Operating-Systems) ([FR](Study-01-Operating-Systems-FR)) | Windows + Linux |
| 02 | [Why C++?](Study-02-Language) ([FR](Study-02-Language-FR)) | C++20 |
| 03 | [Why CMake?](Study-03-Build-System) ([FR](Study-03-Build-System-FR)) | CMake + `FetchContent` |
| 04 | [Why an ECS?](Study-04-ECS-Architecture) ([FR](Study-04-ECS-Architecture-FR)) | In-house ECS (sparse set) |
| 05 | [Why raylib?](Study-05-Graphics-Library) ([FR](Study-05-Graphics-Library-FR)) | raylib 5.5 + raylib-cpp |
| 06 | [Why Asio for networking?](Study-06-Network-Library) ([FR](Study-06-Network-Library-FR)) | Standalone Asio |
| 07 | [Why `plf::colony` to store components?](Study-07-Component-Storage) ([FR](Study-07-Component-Storage-FR)) | `plf::colony` |
| 08 | [Sparse set or archetypes?](Study-08-ECS-Storage) ([FR](Study-08-ECS-Storage-FR)) | Simple sparse set |
| 09 | [How to fetch dependencies?](Study-09-Dependency-Management) ([FR](Study-09-Dependency-Management-FR)) | `FetchContent` |
| 10 | [UDP or TCP, with Asio?](Study-10-Network-Protocol) ([FR](Study-10-Network-Protocol-FR)) | UDP, with an in-house connection layer |
| 11 | [Which test framework?](Study-11-Test-Framework) ([FR](Study-11-Test-Framework-FR)) | Criterion |

---

## Quick start

```sh
# Linux
cmake -S . -B build
cmake --build build -j

# Windows
cmake -S . -B build
cmake --build build --config Release
```

```sh
# optional: install the `game` executable and the engine libraries
sudo cmake --install build                # linux
cmake --install build --config Release    # windows (administrator terminal)
```

```sh
cd Games
./r-type_server    # master server, listens on port 4242
./r-type_client    # in another terminal; enter the server's IP in the menu
```

```sh
cd Games/MyGame && ../game    # run a game written in Lua
```

See the [project overview](Project-Overview) for requirements and details.
