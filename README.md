# GDIM 31 Final: 3D
## Devlogs
### Milestone 1
For this minigame, I created a 3D candy world where the player controls a deer and collects different sizes of candies by rolling a ball. One of the biggest technical challenges was implementing the collection system. In my Katamari script, I used a List “Collectable” to store collected objects and compared collider sizes to determine whether an object could be collected. When an object is collected, it becomes a child of the Katamari, and the ball grows larger. When the ball hits an obstacle, I use Random.Range() to select and drop a random object from the list. I also used two colliders on the ball, one for physical collisions and another as a trigger for collecting objects. This allowed me to keep both the collection and collision systems working.

For the environment design, I wanted to create a colorful and playful candy world. I created different candy materials and reusable prefabs, including small round candies, medium cube-shaped candies, large capsule-shaped candies, chocolate obstacles, and lollipop trees. I also designed a chocolate castle, painted the terrain with strawberry and vanilla colors, and added mountains around the playable area. One problem I encountered was that modifying the terrain height affected the player's starting area and caused the player to fall. I solved this by undoing the incorrect terrain changes and reshaping the surrounding mountains more carefully. My design goal was to encourage players to collect smaller candies first and gradually collect larger ones while navigating around obstacles.

### Milestone 2
TODO.

## Playtesting Reports
### Milestone 1
#### Report 1
Game Developer：Xiangyi Lu

Playtest Experience:

I really enjoyed the colorful background and the variety of food items in the game, including roasted chicken, hamburgers, croissants, donuts, and milk cartons. The cat moved smoothly using the A/D keys and jumped properly with the W key, and the countdown timer was displayed correctly and updated throughout the game.

Bugs Found:

No bugs were found during my playtest.

#### Report 2
Game Developer：Hai Hu

Playtest Experience:

I really liked the soft pink background, which was visually appealing and comfortable to look at, as well as the interesting anime-style character and the variety of food items, such as hamburgers and fried chicken. I especially enjoyed the creative idea of replacing the original kicking animation with a finger-gun gesture, and the game ran smoothly throughout my playtest.

Bugs Found:

No bugs were found during my playtest.

### Milestone 2
#### Report 1
TODO.

#### Report 2
TODO.

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)
