# GDIM 31 Final: 3D
## Devlogs
### Milestone 1
For this minigame, I created a 3D candy world where the player controls a deer and collects different sizes of candies by rolling a ball. One of the biggest technical challenges was implementing the collection system. In my Katamari script, I used a List “Collectable” to store collected objects and compared collider sizes to determine whether an object could be collected. When an object is collected, it becomes a child of the Katamari, and the ball grows larger. When the ball hits an obstacle, I use Random.Range() to select and drop a random object from the list. I also used two colliders on the ball, one for physical collisions and another as a trigger for collecting objects. This allowed me to keep both the collection and collision systems working.

For the environment design, I wanted to create a colorful and playful candy world. I created different candy materials and reusable prefabs, including small round candies, medium cube-shaped candies, large capsule-shaped candies, chocolate obstacles, and lollipop trees. I also designed a chocolate castle, painted the terrain with strawberry and vanilla colors, and added mountains around the playable area. One problem I encountered was that modifying the terrain height affected the player's starting area and caused the player to fall. I solved this by undoing the incorrect terrain changes and reshaping the surrounding mountains more carefully. My design goal was to encourage players to collect smaller candies first and gradually collect larger ones while navigating around obstacles.

### Milestone 2
One of the most challenging technical problems I encountered while developing my final project was making the Gecko NPCs navigate my custom Candy World environment properly. Initially, the Geckos barely moved when the player approached them and could easily become stuck near buildings and other obstacles. I first examined the `Update()` and `GetPositionAwayFromPlayer()` methods in my `NPC` class to understand how the NPCs detected the player and calculated their destinations. I realized that having a NavMeshAgent alone was not enough because the terrain needed a valid navigation mesh, and the buildings needed to be recognized as obstacles. To solve this problem, I added a NavMesh Surface to my terrain and baked the navigation mesh. I also adjusted the NPC's interaction distance, running distance, speed, and acceleration. After testing a Gecko in an open area, I confirmed that its basic movement worked and narrowed the remaining problem down to obstacle avoidance. I then configured NavMesh Obstacle components with Carve enabled on the environmental obstacles. This allowed the Geckos to navigate around objects instead of getting stuck against them. Through this process, I learned how NavMesh Surface, NavMeshAgent, and NavMesh Obstacle work together to support NPC navigation in a customized 3D environment.

Another technical issue I encountered was a `MissingReferenceException` when a captured Gecko was involved in a collision. After examining the `OnCollisionEnter()` method in my `NPC` class, I discovered that the `_explosionVFX` variable referenced a missing GameObject. I created a custom Candy Explosion particle system with a pink color, spherical emission, and a burst of 35 particles to match the visual theme of my game. I saved it as a Prefab and assigned it to the missing reference in the Gecko's Inspector. I also added an AudioSource with Play On Awake enabled so that the explosion sound would play when the effect was instantiated. Finally, I tested the complete interaction, including collecting the Gecko, ejecting it from the Katamari, triggering the explosion upon collision, and removing it from the scene. These debugging experiences helped me better understand the relationship between C# scripts, serialized references, Prefabs, physics, and Unity components. Rather than immediately rewriting entire scripts, I learned to isolate individual problems, test possible causes, and make targeted adjustments without breaking existing gameplay features.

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
Game Developer: Zhiqing Zhang

Playtest Experience:

The game features a wide variety of interactive objects and environmental elements, making the gameplay engaging and visually interesting. The scoring system, restart button, background music, and explosion sound effects all worked correctly during my playtest.

Bugs Found:

Some smaller objects could not be destroyed when kicked, which made collecting points slightly inconsistent.

It was sometimes difficult to distinguish platforms that the player could jump onto from decorative background elements. Improving the visual contrast or adding clearer platform boundaries would make navigation more intuitive.

#### Report 2
Game Developer: Xiangyi Lu

Playtest Experience:

The game provided an enjoyable and polished gameplay experience, with lively cat animations, well-functioning sound effects, and an accurate score display. I particularly enjoyed the relaxing and distinctive background music, which complemented the game's atmosphere and gave it a unique personality.

Bugs Found:

No bugs were encountered during my playtest.

## Open-Source Assets
- [Ground textures and skybox](https://assetstore.unity.com/packages/3d/environments/landscapes/mountain-stylized-fantasy-environment-307488)
- [Quirky animals and animations](https://assetstore.unity.com/packages/3d/characters/animals/quirky-series-free-animals-pack-178235)
- [Building and RPG objects](https://assetstore.unity.com/packages/3d/environments/landscapes/rpg-poly-pack-lite-148410)
- [Dust cloud texture](https://assetstore.unity.com/packages/vfx/particles/fire-explosions/free-stylized-smoke-effects-pack-226406)
- [Sound effects](https://assetstore.unity.com/packages/audio/sound-fx/rpg-essentials-sound-effects-free-227708)
- [Jazz music](https://freesound.org/people/Mrthenoronha/sounds/518918/)
