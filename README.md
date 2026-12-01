[English](README.md) | [Русский](README.ru.md)

# Echo

***This project is no longer maintained. Bugs are possible.***

- **Type:** solo project (learning Unreal Engine 5)
- **Tech stack:** Unreal Engine 5.4, C++, Blueprint, PCG, Behavior Tree, EQS
- **Platform:** Windows

## Description

A learning project made to get familiar with Unreal Engine 5, built with Blueprint and C++. The player controls a mage fleeing the Forest of Eternal Autumn, once the last refuge of the arcane. Now the forest is consumed by the Curse of Schism, and the shadowblade Sentinels allow no escape. The only hope is the sea: the mage has to reach Stratfert, where the salt winds might erase the trail.

The demo is a single level that showcases the core mechanics.

## Controls

- WASD – Move
- Right mouse button – Enter or leave the Focused state
- Left mouse button (in the Focused state) – Darkfire Arrow
- R – Healing Circle
- B – Summon a Spectral bird
- P – Possess the bird / return to your body

## Demo

<a href="https://youtu.be/ukJMSI2QVnQ">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Screenshots

| ![Main menu](img/menu.png) | ![Focused state](img/focus.png) |
|---|---|
| Main menu | Focused state |
| ![Healing Circle](img/healing-circle.png) | ![Spectral bird](img/bird.png) |
| Healing Circle | Spectral bird |
| ![Enemy](img/enemy.png) | ![Map](img/map.png) |
| Enemy | Map |

## What I built

- **Main character (mage):** movement, the Focused state, projectile casting (the Darkfire Arrow) and the Healing Circle, which restores health inside its area and then goes on a long cooldown. There is also a spell that summons a spectral bird for a limited time, with the option to possess it. The character is stunned when taking damage.
- **Tooltips and map boundaries:** interactive tooltips and invisible map boundaries with a death timer.
- **VFX, lighting and sound:** work with VFX, lighting and SFX (footsteps, magic, etc.). I also wrote a simple original melody for the main menu.
- **Map generation and materials:** the map is generated with PCG, and the ground uses a layered material.
- **Enemy AI:** Behavior Trees, EQS and Blackboard. Enemies patrol, attack with swords, parry projectiles and are stunned when taking damage.

## Retrospective

- **Optimization:** The map is poorly optimized.
- **UI:** The UI is simple and stands out stylistically from the rest of the project, especially the tooltips.
- **Visual style:** The styles of the characters, the magic and the map are not fully consistent.
- **Effects:** The VFX turned out too bright because of the glow effect.
- **Scope:** The project is a single level that showcases the mechanics. The narrative explains the abilities and the limits of the map and enemies, but it is confined to this level, and effectively nothing changes in the game.

## Assets and credits

This project is non-commercial. Rights to third-party materials belong to their authors.

- Quixel Megascans (materials, foliage, etc.) – Quixel, Fab
- [Megascans Trees: European Hornbeam](https://www.fab.com/listings/c6f917b6-ffcb-4b86-9d9f-5274ba7f6a8e) – Quixel, Fab
- [Robin_ Bird](https://sketchfab.com/3d-models/robin--bird-ec1c6e2250824c3987cde64ea29ccd52) – Assets_Animated, Sketchfab, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [FX Variety Pack](https://www.fab.com/listings/53531e17-369f-4bba-b493-8588f0dec07b) – Kakky, Fab
- [Paragon: Sparrow (FX)](https://www.fab.com/listings/7d76ddf0-d9ce-4d00-939e-d72793534d01) – Epic Games, Fab
- Characters Kachujin G Rosales and ShadowknightUE_SK, animations – Mixamo

If you are the author of any asset and would like to clarify the attribution or have the material removed from the build, please contact me via Issues in this repository.

## Running the game

Download the archive from the Releases section of this repository, unpack it and run the game's executable. A Windows PC is required.
