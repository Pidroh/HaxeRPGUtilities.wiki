# GOAL: Release the game on Steam in the current format
```

- 
- create a class that 
- create your own 
- try to add attack animation to attacker
- take a look at dungeon encoutners battle footage to think about animations?
 - shake when take damage
 - go a bit back and then go forward
- decide if need small animation when acting or maybe tilting acting actor towards enemy when acting
- investigate if tabs aren't getting refreshed every frame and that is causing tab bug
## 0.19B battle screen animations?

## 0.19C game tab

## 0.19? Scren polish?

Rethink graphics
 - REASON FOR REALISTIC AI: Already in the game I want to get this game out fast
 - REASON FOR ANIME: I want to make games for people who like JRPGs, such as Chrono Trigger and Shin Megami Tensei.
 - REASON FOR FF: FF is also an JRPG...

## 0.???



```

# STORY CANDIDATES
1) Player wants to meet their father, who is an illegal immigrant
2) Player finds out they love killing monsters and goes on a journey to defeat a powerful monster, while getting stronger (very strong synergy with the gameplay)

# PLAYER MENU
3 fields:
 1) Base Stats
 2) Stats with equip
 3) Area information
Area
 - FIRST VIEW: Cumulative level
 - SECOND VIEW: total stat increases, Level increased this round

# TO DISCUSS
- Rethink why you haven't released the game yet (by looking at the goal)
        - Rethink why you need to add a story (developer characteristic? Artistic meaning?)
        - Rethink why you are fixing up the UI (minimum level of quality?)
        - Make a new goal which includes the two things above
- Warning in Reddit that game is not optimized for mobile because hover
- lower drop rate but have fixed drops 
- equipment load time problem: divide by pages?  limit amount? 
- don't want to release a game with boring repetition => automatic area progress 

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
