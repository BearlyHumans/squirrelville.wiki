Food will act as the main source of progress for the player, and defines their state of interaction with the world.

### Player Interaction

Food will have the following interactions directly with the player:

* Be edible while in nimble form, not edible while in ball form
* Can be spat at any time other than while eating another piece of food
* Play a short animation on eat, slightly slow player for this duration, and to act as a negligible timer in-between eating food to give a sense of weight and to avoid absolute spam (less than a second). 
* React to the player's movement based on physics, able to be pushed around, dropped etc.
* Be thrown with a tiny amount of force once spat out, held button press with quick acceleration to allow for fast selection of desired spitting amount.
* Subtly move/fly towards the player's mouth on eat if they aren't directly on top of it anymore

### World Interaction

* Naturally move and roll according to predictable physics

### NPC Interaction
* If a human discovers a piece of displaced food that they own, they will pick it up and store (possibly will need to be one at a time depending on our animation capability), and will then go straight to the nearest bin to throw out, only interrupted if finding another piece of food or the player directly interrupts them in any way
* The food will respawn after x amount of time in their original position