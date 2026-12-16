---
layout: project
type: project
image: img/gif/urara_headpat.gif
title: "Donaru Realms"
date: 2024
published: true
labels:
  - Godot
  - GDScript
  - Game Development
  - Software Engineering
summary: "A personal sandbox simulation and strategy game focused on character relationships, tactical combat, and Realm management."
---
<img class="img-fluid" src="../img/donaruRealms/donaruRealm_banner.png" alt="Donaru Realms banner">

Donaru Realms is my ongoing personal game development project that combines sandbox simulation, role-playing, and strategy. The player manages a Realm and its inhabitants, including fictional characters called Stellars. What started as a simple character-management game has grown into a larger simulation where characters, relationships, health, combat, and the world interact with each other.

## Inspiration

The project takes inspiration from strategy games such as Crusader Kings, Victoria, Europa Universalis, Hearts of Iron IV, and Stellaris, as well as character simulation games like The Sims and RimWorld.

## Gameplay

The player can manage a Realm, explore locations, build relationships, assign jobs, and participate in tactical battles. Each character has individual stats, traits, needs, and relationships that influence their behavior. Rather than following a single storyline, the player can create their own experiences through the sandbox.

Some of the systems I have been working on include:

- **Character management:** Individual stats, personalities, roles, traits, and character histories.
- **Relationships:** Social interactions, affection, opinions, and bonds between characters.
- **Health and nutrition:** Character needs, injuries, body parts, medical treatment, and food management.
- **Combat and exploration:** Action points, character positioning, terrain, visibility, and local map exploration.
- **Inventory and equipment:** Items, equipment, ammunition, and item ownership.
- **World simulation:** Time progression, character behavior, weather, and events.
- **Realm management:** Administration, territory, government roles, and resource management, with several systems still under development.
- **Game modes:** Sandbox play and special challenges with different objectives and rules.

## Development

I develop Donaru Realms using Godot 4 and GDScript. As the project has grown, maintaining the code has become just as important as adding new features. Systems need to communicate with each other without creating unnecessary dependencies or breaking existing gameplay.

One example is the medical system. An injury is not just a decrease in health points. It can also affect movement, character behavior, and the ability to participate in other activities. Developing systems like this has helped me understand the importance of organizing code and separating responsibilities.

## Applying Software Engineering

My experience in ICS 314 has influenced how I manage this project. I now use GitHub issues, branches, milestones, and project boards to organize development. Instead of keeping every idea in my head, I can break larger features into smaller tasks, track bugs, and prioritize work.

Although Donaru Realms is not a web application, many of the same software engineering concepts apply. Configuration management, modular design, documentation, and issue-driven project management help me maintain a project that continues to grow over time.

## Project Status

Donaru Realms is an ongoing hobby project. Several core systems are playable or under active development, while other features remain experimental or planned. The project is also a way for me to improve my programming skills and explore how complex software systems work together.

**Source code:** Currently private.
