## Stages of movement

The player has many movement techniques to provide them with an enjoyable experience, that also switches around to assist them in their ever-shifting goals. There are two forms that can be controlled by the number of food items that the player is currently holding. 

### Nimble

**Food:** 0-10 pieces  
**Abilities:** Walk, sprint, jump, climb, squeak

This will be active while the player is surveying and scoping the area, and provides players with the most vertical movement options to accommodate this.

Each piece of food the player eats while in this form will cause them to move _marginally_ slower.

### Ball

**Food:** 10 pieces  
**Abilities:** Roll, kick boost, gargled squeak

The player can transition into ball form once they are carrying enough food with a button press, and this will primarily focus on creating catharsis by allowing the player to effortlessly move back through spaces they hiked up as a squirrel, and using this speed to reach new areas. As they roll they will make a lot of noise, and alert all nearby humans to chase, accentuating this excitement.

The player's movement here will be heavily reliant on using the shape of the world to gain momentum. Kick boost will give the player a boost to reach these high speeds, but won't be able to take them as far as smart use of the world will.

References:
* https://youtu.be/iv2C8qpD45w?t=320

## Individual movement and ability design: Nimble Form

### Walking

On pushing the analogue stick, players will walk at a swift, but controllable speed. This will mainly be useful for more precise moments, like indoors or on top of trees. 

The squirrel will be completely silent while walking, unless overridden by something in the level, like a security system.

### Sprinting

Players will have one button that does most of their enhanced movement, which will primarily focus around transitioning into and out of sprinting. 

On pressing this button, the squirrel will do a short dash, and then settle into a more consistent sprinting speed. There will be a very short cooldown to avoid spamming, but the player should feel that this action is almost always available, in order to mimic the jitteriness of real squirrels' movement.

Players will make a small amount of noise while sprinting -- with nearby entities able to detect their presence but not pinpoint their location.

### Jumping

Jumping is essentially a short hop to allow for a transition of states into climbing or gliding. Climbing will initiate if a player jumps into an object, and using the dash from a sprint right before a jump will provide extra force that skilled players can utilise to cross distances quickly.

The player will have minimal air control while jumping without gliding, but will move in the same direction as before the jump with the same force.

### Climbing

Climbing will initiate when a player jumps into an object or sprints into it, and will be very sticky. 

The player cannot not fall off while climbing unless they reach the top of the object they are climbing, or if they jump which will send them backwards, then acting as a normal jump.

### Squeaking `out of scope?`

On pressing the squeak button, the squirrel will squeak and attract attention to themselves. This will send nearby humans automatically into an 'alert' state and will react based on their own specific behaviour. On holding and releasing the button, the squirrel will **bark**, with a wider radius of effect, and a comedically aggressive sound.

This can be used in a variety of ways, systems-wise being a tool to manipulate humans to get them to move around, but can also be used as a tool for player expression and humour.

## Individual movement design: Ball Form

### Roll

While in ball form, walking and sprinting is replaced with rolling. This will function as is expected based on natural physics, with the player's speed being based on their current momentum, allowing for exponential speed (to a limit). The player movement will be very loud, and any human in a large radius will become aware of the player's position and will follow the player.

Crashing head-on into an object will stop the player, and set their momentum to 0. If they bump into a smaller object that can be slid off, like a small tree, then their momentum will be slightly lowered, but will slide past it and continue moving.

The aim is to reward clever positioning and movement, and create an exciting moment of incredibly fast action that the player _wants_ to reach.

### Kick Boost

The kick boost will be activated with the sprint button, and will function quite similarly to the dash tied to the sprint, including having the same cooldown system. 

The kick boost will allow the player to give themselves a small boost of speed if they are struggling to use the level in a good way. This will give players a similar experience, and make them feel they have more agency in their movement with such a contrast to their previous moveset in Nimble Form

### Gargled squeak `out of scope?`

The squeak while in ball form no longer serves any impactful systems purpose as the player is almost always making noise by moving, but will have modified audio to sound more gargled, and exaggerate the fatness of the squirrel allowing players to still use humour while in ball form.

## State graph

![Squirrel movement state graph](https://user-images.githubusercontent.com/48305155/116771338-e3916780-aa8d-11eb-9702-effc97d3ec0d.png)

## Fast Travel 

As the player will eventually need to cover quite massive distances as they progress through the game, Koala King will have a giant catapult to act as a one-way fast travel to allow players to begin at the area they are up to, while still allowing them the enjoyment of rolling all the way back at high speeds.