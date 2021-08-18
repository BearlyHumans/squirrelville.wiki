Behaviour
* When approaching an NPC, A popup that says press "E" (keyboard) or press "B" (xbox controller) should appear above the NPC's head. 
* Once the player interacts with the NPC, The game will darken around 30%, and their dialogue box will appear (helping it stand out).
* The squirrel will not be able to move while dialogue is visible.
* When the sentence has finished an arrow should appear in the corner of the dialogue box pointing DOWN (a small animation will make this clearer). 
* When the player presses "E" (keyboard) or presses "B" (xbox controller), the next sentence will appear. 
* Pressing "E" (keyboard) or pressing "B" (xbox controller) should also close the dialogue if that character has nothing else to say. 

Characteristics
* One sentence per dialogue.
* Maximum of 3-5 dialogue boxes in a single interaction.
* The text will be on the HUD layer.
* A sprite of the NPC will appear on the LEFT of the dialogue (doesn't need to be low poly like how the ones in Celeste aren't pixel art).
* Each time a new sentence begins, the sprite should scale up by 10% and immediately return to its normal size (making it look as though the sprite is talking). 
* Each time a new sentence appears, the dialogue box should shake slightly (immediately after the player presses "E" or "B").
* SFX of that NPC should play each time a new sentence appears, and it should stop when the text reaches an end (at same time the DOWN arrow appears).

Example
* This is the closest example I can find that visually describes most of what is listed above

https://www.youtube.com/watch?v=4_YXjp5z7d4

Dialogue order
1. Show core dialogue
2. Trigger event to run code
3. Iterate each extra dialogue one at a time for each subsequent interaction
4. Repeat the last extra dialogue for each subsequent interaction

Implementation
* [How to Create a Flexible Dialogue System](https://youtube.com/playlist?list=PLCGaK2yqfY2IrJYnOnlgdmzWVUFXsRQXA)
* [COOL DIALOG SYSTEM - EASY UNITY AND C# TUTORIAL](https://www.youtube.com/watch?v=f-oSXg6_AMQ)
