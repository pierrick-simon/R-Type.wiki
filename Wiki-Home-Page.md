# R-Type Wiki

Welcome to the **R-Type** wiki: a multiplayer R-Type written in C++20, built on a reusable in-house engine based on an Entity-Component-System (ECS).

This page links to the project documentation. Every document exists in **English** and **French**.

---

## Getting started

| Document | What you will find |
|---|---|
| [README](https://github.com/pierrick-simon/R-Type/blob/main/README.md) | Features, architecture, requirements, build, usage, tests, development tools |
| [Game making guide](https://github.com/pierrick-simon/R-Type/blob/main/docs/GAME_GUIDE.en.md) ([FR](https://github.com/pierrick-simon/R-Type/blob/main/docs/GAME_GUIDE.fr.md)) | Create a game on top of the engine: folder, CMake, window, sprites, input, sound, system order, do's and don'ts |

## The engine

| Document | What you will find |
|---|---|
| [ECS guide](https://github.com/pierrick-simon/R-Type/blob/main/docs/ECS_GUIDE.en.md) ([FR](https://github.com/pierrick-simon/R-Type/blob/main/docs/ECS_GUIDE.fr.md)) | Entities, components, systems, views, the frame, errors, pitfalls, recipes, API cheat sheet |
| [ECS design notes](https://github.com/pierrick-simon/R-Type/blob/main/docs/ECS_DESIGN.en.md) ([FR](https://github.com/pierrick-simon/R-Type/blob/main/docs/ECS_DESIGN.fr.md)) | Why the ECS is built the way it is |
| [Accessibility](https://github.com/pierrick-simon/R-Type/blob/main/docs/ACCESSIBILITY.en.md) ([FR](https://github.com/pierrick-simon/R-Type/blob/main/docs/ACCESSIBILITY.fr.md)) | What the engine offers for accessibility (rebinding, keyboard layouts, input, text, tint), why it helps and who for |

## Comparative studies

Each study answers a "why X rather than Y?" question with explicit criteria, sourced data and a weighted comparison grid.
Index: [English](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/README.md) · [French](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/fr/README.md)

| # | Question | Choice |
|---|---|---|
| 01 | [Why Windows and Linux?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/01-operating-systems.md) | Windows + Linux |
| 02 | [Why C++?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/02-language.md) | C++20 |
| 03 | [Why CMake?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/03-build-system.md) | CMake + `FetchContent` |
| 04 | [Why an ECS?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/04-ecs-architecture.md) | In-house ECS (sparse set) |
| 05 | [Why raylib?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/05-graphics-library.md) | raylib 5.5 + raylib-cpp |
| 06 | [Why Asio for networking?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/06-network-library.md) | Standalone Asio |
| 07 | [Why `plf::colony` to store components?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/07-component-storage.md) | `plf::colony` |
| 08 | [Sparse set or archetypes?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/08-ecs-storage.md) | Simple sparse set |
| 09 | [How to fetch dependencies?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/09-dependency-management.md) | `FetchContent` |
| 10 | [UDP or TCP, with Asio?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/10-network-protocol.md) | UDP, with an in-house connection layer |
| 11 | [Which test framework?](https://github.com/pierrick-simon/R-Type/blob/main/docs/comparative-studies/en/11-test-framework.md) | Criterion |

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

See the [README](https://github.com/pierrick-simon/R-Type/blob/main/README.md) for requirements and details.

Les liens sont absolus, parce que le wiki est un dépôt séparé du code. Ils pointent vers la branche main, mais les docs ne sont pour l'instant que sur feature/docs. Les liens ne fonctionneront donc qu'une fois cette branche fusionnée dans main. Pour les tester avant, remplace blob/main/ par blob/feature/docs/ dans tout le texte.
