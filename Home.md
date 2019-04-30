Welcome to the rasterized-pixels wiki!

## Important Links

GDO Document - [Overleaf](https://www.overleaf.com/read/ggrbyvyrqzdn) <- Please click here to edit the GDO document on Overleaf

* Dominik - Spielmechaniken, Controls and Interfaces, MVP (minimal viable product)
* Martin - Design, Grafikstil, Technische Umsetzung
* Vikram - Kurzbeschreibung des Spiels, Story, Entwicklungszeitplan

## Contents

1. [Game Overview](#1-Game-Overview)
2. [Development Parts](#2-Development-Parts)
3. [3D Models](#3-3D-Models)
4. [Game Mechanics](#4-Game-Mechanics)
5. [Game Design](#5-Game-Design)
6. [Controls & Interfaces](#6-Controls--Interfaces)
7. [Graphics Style](#7-Graphics-Style)
8. [Minimum Viable Product (MVP)](#8-Minimum-Viable-Product-MVP)
9. [Software Setup](#9-Software-Setup)
10. [Development Plan](#10-Development-Plan)
11. [Game Extras](#11-Game-Extras)

## 1 Game Overview

### Story
You save your friend who is captured by a "Boss Enemy". As a savior of your friend, you defeat all enemies in the map to collect the key part, once you collect all the key parts from all the maps, you unlock the door of the "Boss Enemy" and defeat him to save your friend.

### Aspects

* _Attack_: bullets from the hands of the Player
* _Defense_: possible hiding of Player behind an object
* _On Death_: blood colored 3D pixels particle effects

* _Health_: once dead restart level. Health = 10 Points
* _PickUps_: _first-aid_ for health recovery, _armor_ for extra health
* _Levels_: each level has a unique atmosphere. Eg: Forest, House, Cave, etc.

## 2 Development Parts

1. _Collision System_
2. _Model Animations_
3. _Movements -> Player + Enemy_
4. _Particle Effects_
5. _Sound Effects_
6. _Projectile Shooting_

## 3 3D Models

1. _Player_
2. _Player Friend_
3. _Enemy_
4. _Boss Enemy_
5. _Objects -> Trees, Boxes, Rocks, etc._
6. _Enemy Leader (Optional)_

## 4 Game Mechanics

1. _Moving_ (1<sup>st</sup> Priority)
2. _Attacking_ (2<sup>nd</sup> Priority)
3. _Map Change_ (3<sup>rd</sup> Priority)
4. _Health System_ (4<sup>th</sup> Priority)
5. _Collecting Items_ (5<sup>th</sup> Priority)

## 5 Game Design

* _Level Structure:_ different maps, different enemies
* _Features:_ health, armor, pickups

## 6 Controls & Interfaces

### Game Controls
* _Movement:_ {Up, Left, Down, Right}, {W, A, S, D}
* _Interact:_ E
* _Attack:_ Space Bar


### Game UIs
* _Menu_
* _Dialog Displays_
* _Story Screen_
* _Health System_

## 7 Graphics Style

* _Multi-color Palette_
* _3D Pixel Model_

## 8 Minimum Viable Product (MVP)

* _4 Levels_
* _Boss Enemy fight_

## 9 Software Setup

1. MonoGame 3.6
2. Visual Studio 2017
3. GitHub
4. LaTex
5. Blender 2.7
6. Audacity

## 10 Development Plan

1. 1<sup>st</sup> Milestone
Models, Character Movement, Spawning, Map Change, Collision, Attacking

2. 2<sup>nd</sup> Milestone
Animations, Complete Maps, Particle Effects, Player Feedback

3. 3<sup>rd</sup> Milestone
Polishing, Lighting Adjustments, Menu Design

## 11 Game Extras

1. _Inventory Shop_: to buy weapons with superpowers
2. _Enemy Leader_: defeat enemy leader at each level to get keys
3. _Special PickUps_: double bullets, speed bullets, etc.
4. _Atmosphere_: snowfall, fireballs, rain, etc.
5. _Special Moves_: SpaceBar = QuickMove(zoom), Circle Bullet(Slash in Circle), etc.