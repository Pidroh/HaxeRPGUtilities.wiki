# GOAL: Setup all RPG mechanics of Brave Ball and polish them into a nice, balanced idle game experience
```
- Or have initial log "You are home" and "You are sleeping"
- clean up empty squares in beginning of game
- think of some information to hide after first cutscene
- possibly move some information to equip screen
- make text empty in story button after cutscene
- consider making next area and restart area empty buttons when disabled too
- have an option for attention in action API for player
- make next area button have attention after area is unlocked, but take out attention as soon as you change areas. Put attention back whenever you enter a area where the next area has not been cleared yet.
- enforce attention in button view
- [ ] play test game to find problems and fix them
- [ ] Manually test old save (will automate later I guess)
- [ ] Run tests
- [ ] Update version name on View.hx
- [ ] Update world version on WorldData
- [ ] Update version name on analytics
- [ ] Go to currently running version and export a valid save file to the node "saves" folder
- [ ] create TODO task to make analytics dev build after release
- release
- put gendo stuff in envelope with address
- send gendo task
- create system to mark itch-io as separate version in analytics
- itch io release

## 0.10E QOL and bug fixes
``` 

# NEW REGION TAB


# CURRENT THOUGHTS ON END GAME
Have periodical amount of enemies that get stronger culminating in a boss fight for Lagrima. Enemy amount doesn't have to scale beyond a certain amount even though some scaling for lower levels would be nice, but later on quantities should stabilize. Enemies after a boss should be weaker. One possible idea is:
1, 2, 3, 4, 8, with '4' having most enemies. Then 2 4 6 8 12. Not necessarily like that but similar. I mean, not necessarily the boss having 4 levels higher but maybe having higher stat multiplers in a balance way? Has to figure it out and be careful balancing. 
Have advanced items which only drops in higher areas, at a lower probability (best DPS katanas which are much stronger than daggers but a bit slower, Gigas Blade which is the slowest weapon but has better DPS than normal items including daggers, worse than katanas though. And Hyperknife, which has the best DPS of all those. Furthermore, those items take more resources to upgrade AND the chance of one of them dropping as a magical item is also reduced)
READ THIS WHILE DESIGNING: https://gamebalanceconcepts.wordpress.com/2010/07/07/level-1-intro-to-game-balance/

# PRESTIGE SYSTEM SHOP?

# DISCUSSION:


# CHRIS FEEDBACK (21/October)
- log hard to follow (fade in new stuff?)
- equipment tab know how many new items
- find a way to reduce clutter (make the UI like final fantasy IX?)
- add some small spell - skill system to the game that could be used in Brave Ball but then have to decide what you want to do to some degree
- stats like what will be in brave ball - what will be in Brave Ball? 
    (I'm thinking HP, max HP, Attack, Defense, Magic Attack, Magic Defense, Max MP), with Magic affecting only elemental attacks? Maybe I need to decide what SKILLs to have (low scope or high scope!? Low scope is better for now I think, then expand later... There are just too many unknowns I still haven't faced to have a complex system at this point of the game. So have a core set of abilities that are unchanged just sounds better.)
- *cleared:* have the equipment tab go all the way to the bottom
------------
