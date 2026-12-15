# Simple RPG

A third-person action RPG prototype built with Unreal Engine Blueprints. This practice map focuses on the paladin's movement, item interactions and melee animations.

![Simple RPG gameplay](Docs/Paladin.png)

## Run the project

Open **MakeYourGame.uproject** in Unreal Editor 5.9. The project opens **Content/Level/Map**. Press **Alt + P** to play. The first launch can take several minutes while Unreal prepares the landscape.

| Input | Action |
| --- | --- |
| WASD and mouse | Move and look around |
| Left Shift, Left Ctrl, Space | Sprint, crouch, jump |
| V | Change camera |
| F | Interact |
| Q | Equip or put away the sword |
| Left and right mouse buttons | Attack and block |

## Explore the Blueprints

- **BP_Warrior** handles player input, movement and interaction.
- **BPI_Interaction** and **BP_Sword** connect the character to the pickup.
- **BPA_Animation** combines locomotion states with animation montages.
- **HitActor** checks for hits during an animation. **BP_Brute** tracks damage and health.

![Character animation graph](Docs/Animation.png)

[Original tutorial playlist](https://www.youtube.com/playlist?list=PLJmt27moz_UzxbM2aiIJdqDBN0WI8kRSO) · [Portfolio](https://gavdzinskyiveacheslav.github.io/game-dev-portfolio/study-works.html#unreal)
