 # GOAL: Steam beta with test achievements
```
- achievement model in battle manager
- call achievement model update in battle manager
- create achievement model update
- move general game persistence data to battle manager
- save achievement data
- load achievement data
- achievement control to gricontrol
- 


BattleManager maintains global data and achievement model
BattleManager calls achievement model methods
  Achievement model calls reusable achievement methods
BattleManager interacts with generalData save, handles saving and loading

ControlCharacter interacts with battlemanager and with ViewCharacter to feed UI

- add achievement data  
- create code to check achievements every frame
- First achievements based on globals system

- defeat Wolf 5
 - defeat Toberry 5
 - defeat Adamanstoise 5
 - clear first area
 - defeat first boss
 - clear 20 areas

### VERSION RE0.03

# polish / optional
- show skills on equip screen left portion
- hover on skills in equip screen
- move level up, soul crush, sleep to small buttons and whatever else
  - change sleep to peace button? or pause button? or just really make it usable whenever you want
    - if it is usable when dead, make it so dead recovery overwrites resting recovery? 

- you keep thinking about your goals for the year, but you forget about the players. How to make a great game for the players should be your priority.

- will likely do achievements later after UI port is done, but Steam porting should also be starting around here. Probably only what to add achievements to Steam port?

```



# TO DISCUSS
- offline progress
- change way to load images, to automatically generate image loading code using a script x-x
- procedurally generate achievement images (unity? python? javascript? node? python seems good if usable. Or C#)

# UI system design

### UI elements
Can have text, sprites, 9patches.

### Offset 

### Layout
Supports both horizontal, vertical, overflow

# UI investigation
Inkscape will be the UI making tool for now... Or not since you want to programatically enforce a lot of things. Maybe will just have a tool for visualizing the UI? Or not? Sounds faster to just draw from inkscape?

# KHA investigation
Could draw the font using font size 11, bitmap font also nicely generated. KHA takes a long time to compile and is a bit unstable with many things not implemented


# MAIN QUEST SYSTEM
my current idea is to have lagrima continent as it is, free progression, and have the story area be a single region called main quest where you have a bunch of areas. And have the main quest reset whenever you lose (state this somewhere). The main quest is procedurally generated but mainly from hand inputted data. The story will trigger whenever you clear an area. There will be areas without enemies.


# LOOT VISUALIZATION DISCUSSION
### Options
WINNER: Battle Result button
- put all battle results in a window that appears after you click it (Battle Results button)
 - potential for cool animations
 - closest to traditional RPG result screens (GOOD) 
- popup with all items gotten (accumulates as you get them)
 - nice, no super drawbacks, used in Arcanum

### Bad choice
- put them in a log with other things
  - already did in previous game
  - not good because it gets mixed up with a lot of other information
  - you want to lose log
- just show when you get it and then disappear
  - bad because hard to know what you get when idling  

- requirements
 - player to know that an item dropped the moment it dropped (which item is not important)
 - player to know that he has new items he hasn't checked
 - player to know what dropped while he was idle

# STORY STRUCTURE

- character wakes up and goes off to battle
- Character thinks about chancellor and if he is doing a job - scene cuts off to chancellor telling the king he knows just the one to save the princess
- he meets chancellor who says he the preparations are ready and the king is waiting for him
- The king is impressed that the one to kill is MC. He explains everything to him. The caretaker of the princess says she will tag along.
- MC and caretaker talk on the way, making their bad relationship clear.
- Flashback with why caretaker is tagging along
- Stronger monster is guarding the area, defeat the monster
- princess says that man is dangerous and runs away with the caretaker
- MC realizes princess can use magic and is puzzled
- MC reaches the princess and asks why she is running away and why she can use magic, princess says she knows MC is the capturer. He says that he has no choice but to kill them. Princess tells him to make a deal. MC refuses and says he would rather fight her. Caretaker warns to kill herself if he doesn't comply.
- The 3 of them go back to the castle, princess tells him that the plan is to kill the king. She doesn't reveal her past though.
- The king thanks them. MC decides to train a bit more before continuing fighting.
- The 3 of them get together to explain the plan, that the princess wants MC to get the sword of immortality that can kill the king. The chancellor disagrees, trully concerned about MC. Princess says MC should decide and leaves.
- Princess and King talk, princess convinces King to let MC go after the crystal. Princess is pretending to want to help the king control the world.
- King calls a secret conference to give MC the mission of getting the crystal in the name of justice and to avoid a war, (King just wants to take over the world). MC then suggests that instead of ilfitration, they should go under pretense of a friendly dinner, a mission of peace. MC suggests someone important from the castle go to. King suggests the princess go. 
- The 3 of them get together, chancellor is angry at the princess (who wanted to create a situation which forced MC to get the sword), princess is at angry at MC for dragging her into this since she knows MC wants to kill her. Princess explains they are going to go get the crystal, that they don't have to get the sword too, only if MC wants. Chancellor asks to talk to MC alone(or vice-versa). MC says it's fine, that he is going to kill the princess. Chancellor says that the whole thing is too dangerous and that he should refuse. MC disagrees and leaves with the princess.
- before they leave, the caretaker is a bit worried
- They travel to the country and thank the hospitality.
- MC mocks the princess for being angry, asking if she thinks MC will kill her. MC tell her he is not sure if she kill her or not. Princess hints at the strength of the crystal.
- MC and princess meet up the nearby lord of the monsters defeated by MC, princess uses her power to talk to him, telling that he can take over the castle and the whole city after they kill the king (maybe the princess will the monster lord the plan before the screen cuts off)
- It is the last day, they thank the hospitality once again and at night, MC kills the king, everybody in the castle  and steals the crystal, monsters come and they run away, the caretaker is confused but the princess explains to her what is going on
- They head off to the cavern of the Mortality Sword, the princess is worried the monster may be too strong. Then they share their first kiss
- MC gets the sword and they decide to head back.
- Caretaker says she found a document some time ago about the parents of MC and she wants him to read it. He says he will do it later.
- MC and the chancellor meet before giving the crystal to the king. MC explains that he plans to reset the world using the crystals. Chancellor is against it, MC asks for time to think.
- MC goes deliver stuff to the king, then goes read the document. It does not show what is inside the document.
- caretaker asks MC if he is okay after reading the document, MC says he is fine and asks for the caretaker's pendant
- MC, a bit shaken,  goes meet up the chancellor, gives him the pendant, explaining it explodes after 30 minutes, that he should activate it inside the army of the king
- MC kills the king, which releases a phoenix
- after the battle, princess asks him what they are going to do about the king's death. MC explains that he has given the chancellor the pendant to kill the army, saying he made up a lie about it taking 30 minutes. Princess says that the chancellor will die if he does that. MC stays silent and an explosion happens. They go check.
- The chancellor is alive, MC tells him he knows about the fact that the chancellor was the one who convinced the king to kill his parents. The chancellor laments that his life as a human is over, and now he must live as a dragon. Yet he will not give up on making Lagrima a better place and leaves to get the third crystal
- MC meets up with princess, says that she knew, that she was the one who made him find the document, to manipulate him. She agrees. She asks him if MC is angry at her. MC says she doesn't have any strength to be angry and just cries at her lap. MC says that she will recreate the world, no matter what happens. The princess just stays silent. MC thanks the princess and says she loves her. The princess says she loves her too.
- They are heading for the third crystal but the princess seems to have something on her mind
- MC gets ready to fight the chancellor, they have one last warm talk
- princess begs MC to not reset the world, to make it into a better place. MC says that she wish she could. But that she had come far, and commited many sins for the plan. That she has to finish the plan. They fight. MC tells her not to worry. That the princess will be there inside his world, just without the suffering. The princess says that suffering is part of being alive and that she is glad MC gave her that will to live. And that she doesn't want to be in MC's new world. She respects her wish, and the princess walks as MC walks into the light to remake the world.
- MC remakes the world



# NEW GAME FLOW
- Show privacy policy alongside logo
- after clicking on privacy, show game buttons
- When player presses Start Game

# STORY CANDIDATES
1) Player wants to meet their father, who is an illegal immigrant
2) Player finds out they love killing monsters and goes on a journey to defeat a powerful monster, while getting stronger (very strong synergy with the gameplay). 
3) Player is hired to save the princess, but the kidnapping, the princess, the king, are not what they seem

# PLAYER MENU
3 fields:
 1) Base Stats
 2) Stats with equip
 3) Area information
Area
 - FIRST VIEW: Cumulative level
 - SECOND VIEW: total stat increases, Level increased this round?



# REGION MENU
- has scroll menu with regions, showing max area
- has scroll menu with areas
- has enemy data with Fight button
- unlock region puts red thing on the tab

# ELEMENTS
Attack Spells deal damage scaling on magic attack. If weak, damage is doubled. If resistant, damage is halved.
Actors can have multiple weaknesses
how to implement element of attacks? (LEANING TOWARDS STRING FOR SIMPLER ACCESS AND FLEXIBILITY)
    1) use an int (will need to have information for elements that is both number and not number oriented, for elemental attack boosts and elemental defense stats, but then it will be simple to handle weakness and what else)
    2) use an string (simpler access)

# AREA GENERATION
- GOALS: 
 - Different elemental weakness on enemies
 - Different characteristics on enemies (high defense, high speed, high attack, high mdef)
 - Bosses in Lagrima Continent
- AREA EXAMPLE:
 - Fire Cavern 1, 2, 3: all enemies are fire elemental, enemy characteristics are random
 - Dog Fields: enemies elements are varied, enemy characteristics are of dog type (high speed)
- same type of area does not repeat more than once (Fire Cavern & Fire Cavern II)
- procedurally generate the base data with a random seed 
 - two base elements (can be represented as one if you want by using %?)
 - have a repetition count for how many times the base elements were generated in high hierarchy (fire cavern VS fire cavern II)
 - have a repetition count for how many times the base elements were generate in a low hierarchy (fire cavern II 1, fire cavern II 2, etc), and how many low hierarchy elements there are in general (fire cavern II 2 of 4)

 # SOUL CRUSH EQUIP 
 - write new soul crush specification (reset equipment to it's item type if there is an item type, if no item type give up on item types and just do the previous system but only scaling some stats like attack life max defense etc and reset upgrade levels - also keep items for all sets)


# SUBGOALS
Get new experience with releasing a HAXE game on Steam. Having a game on Steam that you can use in various ways. Experience with upgrading the capsule image. Seeing how updating the screenshots changes the view of Steam users. Experience with integrating the Steam API in Haxe. Experience with getting wishlists through web game. 

# EQUIPMENT SET SYSTEM
- Clicking on an equipment set will automatically switch to that set
- Currently selected equipment set will be like region selection
- can also change sets from the battle view
- 

# IDEAS FOR ENEMY SCANNING IN BRAVE BALL
- FF7 System (spell to scan)
- Book 1 (buy individual enemy information)
- Book 2 (buy stat information, can see that stat for every enemy)
- book 3 (buy region information - get access to all stats of all enemies of a region)



# ITEM UPGRADE SYSTEM
- Upgrading item costs money
- Each upgrade increases attack by 1
- Max upgrade level is 3
- Reaching limit rewards with limit stone x n
- need limit stone x n x 3 to limit break, which increases max level by 3
- max limit level is 3
- when at level 9 limit level 3, can do Ascension with a Crystal
- unlock upgrades after soul crush level 1
- unlock limit break after reach level 25 (soul crush level 1)
- unlock ascension after level 45 (soul crush level 3, enable at soul crush level 2)


# CURRENT THOUGHTS ON END GAME
Have periodical amount of enemies that get stronger culminating in a boss fight for Lagrima. Enemy amount doesn't have to scale beyond a certain amount even though some scaling for lower levels would be nice, but later on quantities should stabilize. Enemies after a boss should be weaker. One possible idea is:
1, 2, 3, 4, 8, with '4' having most enemies. Then 2 4 6 8 12. Not necessarily like that but similar. I mean, not necessarily the boss having 4 levels higher but maybe having higher stat multiplers in a balance way? Has to figure it out and be careful balancing. 
Have advanced items which only drops in higher areas, at a lower probability (high DPS katanas which are much stronger than daggers but a bit slower, while also having some pierce damage, Gigas Blade which is the slowest weapon but has better DPS than normal items including daggers, worse than katanas though. And Hyperknife, which has the best DPS of all those. Furthermore, those items take more resources to upgrade AND the chance of one of them dropping as a magical item is also reduced)
READ THIS WHILE DESIGNING: https://gamebalanceconcepts.wordpress.com/2010/07/07/level-1-intro-to-game-balance/

# PRESTIGE SYSTEM SHOP?




# CHRIS FEEDBACK (21/October)
- log hard to follow (fade in new stuff?)
- equipment tab know how many new items
- find a way to reduce clutter (make the UI like final fantasy IX?)
- add some small spell - skill system to the game that could be used in Brave Ball but then have to decide what you want to do to some degree
- stats like what will be in brave ball - what will be in Brave Ball? 
    (I'm thinking HP, max HP, Attack, Defense, Magic Attack, Magic Defense, Max MP), with Magic affecting only elemental attacks? Maybe I need to decide what SKILLs to have (low scope or high scope!? Low scope is better for now I think, then expand later... There are just too many unknowns I still haven't faced to have a complex system at this point of the game. So have a core set of abilities that are unchanged just sounds better.)
- *cleared:* have the equipment tab go all the way to the bottom
------------
