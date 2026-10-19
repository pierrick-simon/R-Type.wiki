# R-Type Wiki

Welcome to the **R-Type** wiki: a multiplayer R-Type written in C++20, built on a reusable in-house engine based on an Entity-Component-System (ECS).

Every page exists in **English** and **French** (pages ending in `FR`).

---

## Getting started

| Page | What you will find |
|---|---|
| [Project overview](Project-Overview) | Features, architecture, requirements, build, usage, tests, development tools |
| [Game making guide](Game-Making-Guide) ([FR](Game-Making-Guide-FR)) | Create a game on top of the engine: folder, CMake, window, sprites, input, sound, system order, do's and don'ts |

## The engine

| Page | What you will find |
|---|---|
| [ECS guide](ECS-Guide) ([FR](ECS-Guide-FR)) | Entities, components, systems, views, the frame, errors, pitfalls, recipes, API cheat sheet |
| [ECS design notes](ECS-Design-Notes) ([FR](ECS-Design-Notes-FR)) | Why the ECS is built the way it is |
| [Accessibility](Accessibility) ([FR](Accessibility-FR)) | What the engine offers for accessibility (rebinding, keyboard layouts, input, text, tint), why it helps and who for |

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
cmake -S . -B build -DCMAKE_CXX_COMPILER=g++-14 -DCMAKE_C_COMPILER=gcc-14
cmake --build build -j

# Windows
cmake -S . -B build
cmake --build build --config Release
```

```sh
./Games/r-type_server
./Games/r-type_client
./Games/r-type_poc       # runs the ECS test suite
```

See the [project overview](Project-Overview) for requirements and details.
