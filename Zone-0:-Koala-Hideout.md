# Zone 0 Overview

![Koala hideout map](https://user-images.githubusercontent.com/48305155/118384893-7e24a580-b64d-11eb-9b2b-a4e651d39f6e.png)

## What is the purpose of this zone?

The Koala Hideout is Koala King's place of operation, and will be the player's most visited location by the end of the game. This makes the area unique in that it needs to function in many different ways as it needs to fulfil many purposes. Broadly, these purposes are:

**To be a tutorial, and ensure the player understands the basics of the game world**

_What does this mean?_

* Teaching the player their critical moves, i.e. moving, jumping, gliding, and eating and spitting
* Teaching (if time permits) the loop of collecting and returning food to Koala King
* Teaching that the squirrel can't climb upside down

**To be enjoyable to move backwards through**

_What does this mean?_

* To make it easy to move quickly in ball form to give players a cathartic release
* To provide opportunities for expression

**To be rewarding for expert players**

_What does this mean?_

* To have routes that are naturally discovered in line with the players' increasing skill during the game

**To create exciting close calls from humans when returning**

_What does this mean?_

* To have a carefully designed chokepoint to have humans _just_ miss catching the player as they enter the forest

### General AI Outline

* Koala King will collect the player's spat out food (need to think of how)

### Layout / Critical Path

![Koala hideout critical path map](https://user-images.githubusercontent.com/48305155/118384905-95fc2980-b64d-11eb-8d8f-1888f1b12c4d.png)

The critical path of the level changes depending on whether the player is exiting or entering the forest.

**For exiting**

This is designed to teach the player their movement abilities in a layered way, that slowly move into more complex moves requiring combinations of the previously-taught ones.

The first is a low risk climbing wall that players will need to climb to get over, with no failure state, or any other path to take.

The second is an overhanging hill, with trees that allow the player to jump over, rather than climb. This will teach the player to use their environment in clever ways

The third and final is almost the same as the one before, but with trees too far to jump right onto the hill, instead requiring gliding. 

The player will then follow the path into The Suburb.

**For entering**

This will be essentially a straight shot down the forest, with a huge ramp leading in to add huge speed. Players will roll right over the hills, and an incline at Koala King will stop them right at their destination.

