## General

The camera will have a third-person perspective and will attempt to avoid large obstacles like walls. If the squirrel becomes obstructed, they will be shown as a silhouette. Smaller objects like trees, signs and furniture won't affect the camera.

## Outdoors

While outdoors, the camera will be zoomed out to give the squirrel a wide field of view. The player should feel comfortable while outdoors as this is where squirrels thrive.

## Indoors

While indoors, the camera will be positioned closer to the squirrel to make the squirrel feel small while inside the human's abode.

## Itemized Requirements:
- Camera follows player at a fixed rate (no acceleration for player movement)
- Camera is by default in a good position to avoid squirrel-sized obstructions (e.g long grass)
- Camera always keeps the squirrel near the center of the screen
- Camera has some sort of collisions with obstacles, and/or moves closer to the player to avoid blocking los.
- Camera can automatically follow the player when they climb horizontally around obstacles.
- Camera will bias towards sitting above and behind the squirrel when no input is sent.