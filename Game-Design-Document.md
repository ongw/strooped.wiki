## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)

---

### Game Design

#### Objective
A fast-paced game where players select labelled tiles to match the text colour of an indicated tile to score points. 

#### Gameplay Mechanics
Players will select tiles with touch input, and the labelled tiles will move between each game iteration. As the score increases, the player's life points will decrease more quickly, giving them less time and increasing the difficulty.

#### Level Design
A single continuous level. There is a grid of color tile, a label for score, and an indicator for life points. The game round will end when a player makes a mismatch or fails to select correctly in the allotted time.

[Back to top ^](#)

---

### Technical

#### Scenes
* Main menu
* Main game scene
* A local high score board

#### Controls/Input
Single touch input. Players will select tiles by tapping.

#### Classes/SKS
* Classes
   * GameScene
   * MainMenu
   * ColorTile
* SKS
   * GameScene
   * MainMenu

[Back to top ^](#)

---