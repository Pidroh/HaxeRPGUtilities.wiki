# TODO
```
- 
- add little text to make it clear it will be a cutscene once you trigger the button
- change button label when cutscene unlocks
- have a bool for in memories to replace the function of the current visible button, if in memories it no longer triggers cutscene button but can be accessed from the battle area. Or maybe don't have in memory and just use times cleared > 0
- Keep visible button as a way to decide when to show on battle area (also take into account inmemory)
- Start with wake up button, which triggers the story.
- Then you unlock advance area. 
- Equip tab only unlocks after you get your first equipment
- Memory tab has explanation text saying it is for rewatching cutscenes
- Memory tab only unlocks after you complete two cutscenes
- create data features that allow for "new" "watched" labels
- resume watching
- new cutscene label
- watched label
- change story tab to memories
- prepare 
- create polish tasks for story (resume watching, watched label, etc)
- "Skip scene" button
- "Watch later" button
- closing the window becomes 'watch later' effect
## 0.06C

- Clear story-themed goal bound into the gameplay
  - # Explore town outbounds (get to area 5)
  - usually ties into the story (?)
  - When you complete a goal you can click on a button to collect a prize
## 0.06D



get other tasks from wiki
## 0.07

	

DISCUSSION:
Water effects like this game
https://www.gematsu.com/2021/10/open-world-action-rpg-honor-of-kings-world-announced
0.07: story scene for choosing between two pieces of equipment. which will explain the difference between them
Change item generation to be based on enemy level instead of attack
Generate enemy based on battlearea in a periodic way
- add some kinda of player state on player battle view to show player is recovering (or healthy?)
- retreat is not a good term (because it )
- level up button disappearing not so good
- log hard to follow
- equipment tab know how many new items
- have the equipment tab go all the way to the bottom
- find a way to reduce clutter 
- add some small spell - skill system to the game that could be used in Brave Ball but then have to decide what you want to do to some degree
- stats in the actual game
- overlay on mdef for 
- "Leave house" => sounds like the player is in the house, and leaving would be an action
- show which stats go up when you level up
STORY SPECIFICATION:
Interacting with a cutscene WILL ALWAYS "advance the story" or the world. If you skip the cutscene or if you watch later, if you complete the cutscene normally, everything will advance the story. However, if you skip, then there will be no notification in memory. If you watch later, there will be a notification to watch later.
```