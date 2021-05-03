# Begin Screen
This is the screen that allows the player to resume their game - or override their current save and start a new game. We decided to not have a multiple save function for the scale of this project, as this is something we can always implement later.

### Features:
1. When hovering over a button, the text should enlarge by roughly 10% and the colour should change to #FFFFFF (White).
2. When a button is selected, it should instantly transition to the next page. To keep it minimalistic, there is no animation or effect needed on the text. To indicate it has been pressed a small sound effect should play.

Example:
![begin screen layout](https://user-images.githubusercontent.com/72909556/116876477-e3e15c80-ac5f-11eb-8ecc-555fc8ff2552.png)
(3840 x 2160 px)

### Buttons:

**Resume Game**
1. this function only appears if the player is returning back to the game. 
2. when pressed it should return the player directly back to where they left off last time they exited the game. There will be no transition for this unless there is a long loading time. Which in that case we will design a simple loading screen.

**New Game**
1. if this is being pressed for the first time, the screen will transition to black and the intro cut-scene will play - putting the player into the game.
2. if the player has already started a game, and this is being pressed instead of "Resume Game", then a Y/N prompt appears, asking the player if they would like to override their current save. The transition for this button will be an instant pop up of the Y/N prompt, with the Begin screen still in the background. 

_It is important that the Y/N prompt starts on 'No' in case the player is spamming a button and accidentally deletes there save_

### Animation