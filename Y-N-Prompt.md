# Y/N Prompt

this will appear when the player is exiting the game, overriding a save, or exiting to the Main Menu. It should appear in the centre of the screen with the previous screen in the background. The screen behind should have a dark filter (40% opacity) on top so it is easier to see the Y/N prompt. The transition of the prompt appearing should be instant. 

- (all buttons should have Traffic4 font - found here https://www.dafont.com/traffic-01-06.font)

Example:
![Y-N prompt layout](https://user-images.githubusercontent.com/72909556/116879000-6fa8b800-ac63-11eb-8ed0-6090402e4405.png)
(3840 × 2160 px)

on this particular prompt, the selected option should be underlined, making it extra clear which of the two is selected.

### Buttons:

**Yes**

if the player presses yes, it should instantly close the Y/N prompt and confirm the action.

**No**

if the player presses no, it should instantly close the Y/N prompt and decline the action, taking them back to where they left off.

_It is important that the Y/N prompt starts on 'No' in case the player is spamming a button and accidentally deletes there save_

