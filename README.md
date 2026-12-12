# ClickAndCare (Web Build)

A charity merge/idle game that raises awareness of animal shelters and the
importance of caring for animals. Merge identical pets to heal them, level
them up and find them a new home.

<p align="center">
  <img src="docs/gameplay.png" width="320" alt="Gameplay">
  <img src="docs/gallery.png" width="320" alt="Pet gallery">
</p>

▶ **[Play in browser](https://sddney.github.io/ClickAndCareWeb/)**

> This repository contains only the **WebGL build** of the game. 
> Source code, assets and the full project history are in the team repository:
> **[Ansar3141/ClickAndCare](https://github.com/Ansar3141/ClickAndCare)**

## About

In Kazakhstan, hundreds of thousands of stray animals are caught and euthanized
every year, and shelters are overcrowded and short on resources. ClickAndCare
is a game that encourages empathy and responsible attitudes toward animals.

Built by **SkyPlus team** as a team project. 

## How to play

- There are **3 animal types**, each with **5 growth levels**.
- Merge identical animals to heal them and raise their level.
- Pets give you **paws** (the in-game currency) every 10 seconds; higher level
  means more paws.
- Spend paws to buy new animals. Pets can only be placed on a limited number
  of cells.
- A pet at the last stage can be **adopted** and leaves the shelter, giving you
  **tokens**. Use tokens to buy new cells and increase income.
- Earn achievements for finding homes for pets; adopted pets are saved to a
  gallery as memories of the friends who stayed at the shelter.

## My contribution (Unity / UI developer, MVP owner)

**Taking the project to MVP (Trails program, 3 months)**
- Took responsibility for finishing an early-stage project and bringing it to MVP for presentation at GameDev Fest 2025
- Built the **WebGL build** of the game and adapted it to different device resolutions
- Recruited additional contributors, mainly artists, to polish the project
- Sent the game to GameDev Center for feedback and iterated on it based on that feedback
- Presented the project at GameDev Fest 2025 (Astana hub)

**Development**
- **Onboarding tutorial:** step-by-step logic and UI (input blocker, pointer, dialogue windows) built on a scalable dialogue system
- **Tap-to-heal mechanic** with UI and particle effects
- **Pet gallery** and **achievements system** (saving, display window, pop-ups when earned), plus error and warning pop-ups
- **New currency** with its logic and shop purchases
- **Responsive UI:** anchors optimized for different devices, cell generation that adapts to screen resolution, fixes for non-working buttons and windows
- **Animations:** set up idle, heal and adoption animations for 3 animal types across 5 levels from ready-made assets

## Tech

Unity, C#, WebGL



