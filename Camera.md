## General

The camera will use a third-person perspective and will attempt to avoid large obstacles like walls. If the squirrel becomes obstructed, they will be shown as a silhouette. Smaller objects like trees, signs and furniture won't affect the camera.

## Outdoors

While outdoors, the camera will be slightly more zoomed out to give the squirrel a wide field of view. The player should feel comfortable while outdoors as this is where squirrels thrive. The camera will follow an egg-shaped axis to assist with horizontal jumps if the player requires, [for example here in Super Mario Odyssey](https://youtu.be/zT9Q5OHx0s8?t=1654) 

![Far camera](https://user-images.githubusercontent.com/48305155/116772774-79c88c00-aa94-11eb-8768-db06dbc1b5ed.png)

## Indoors

While indoors, the camera will be positioned closer to the squirrel to make the squirrel feel small and the area feel unknown and unsafe.

![Close camera](https://user-images.githubusercontent.com/48305155/116771428-9bbf1000-aa8e-11eb-96db-81427f4f9409.png)

## Itemized Requirements:
- Camera follows player at a fixed rate (no acceleration for player movement)
- Camera is by default in a good position to avoid squirrel-sized obstructions (e.g long grass)
- Camera always keeps the squirrel near the center of the screen
- Camera has some sort of collisions with obstacles, and/or moves closer to the player to avoid blocking los.
- Camera can automatically follow the player when they climb horizontally around obstacles.
- Camera will bias towards sitting above and behind the squirrel when no input is sent.