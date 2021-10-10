# TODO
```
- 
- balancing typedef - time to kill first enemy
- balancing typedef - time for first level up
- balancing typedef - time for first area progress
- bm enforce balancing time to kill first enemy
- bm enforce balancing time for first level up
- bm enforce balancing time for first area progress
- game not being balanced needs to be fixed before release (most important thing right now I guess)
- clean log when reset
- add some kinda of player state on player battle view to show player is recovering (or healthy?)
- only show area window once you go to area 3
- make retreat come after advance
- going to no enemy area should make you rest 
- fix reset area progress bug
- Should not show next area progress number, just bar is simpler
- maybe not show XP necessary for level up either
- use generate in procedural to create array of procedural units for the areas
- use area nouns + prefix to generate area names
- make model have a "area changed this frame" bool
- have main read the area changed this frame bool and react by recalculating enemy name by using a random predictable method (always generates same enemy for the same area), get a random enemy name and use area prefix to show enemy name

- FEATURE: enemy spawn time - no enemy when changing areas, takes a while for them to appear. Also some time between enemies

Put event system description in Wiki for prototype 0.0D2(new page but mention version)
    # Event System
    Events generally kept in Battle Manager and not persistent
    Some events will be persistent, such as unlocking an area, entering an area, levelling up
    # Area Generation System
    NAME
    Has an noun and an adjective. Create all possibilities. When repeating, put a II, for now. Subjects and adjectives are associated to tags when necessary(both 'sea' and 'water' have the tag 'water')
    ENEMY NAME
    Adjective + name. 
    VERSION 2: Some enemy names are exclusive to certain tags (mermaid, shark only in water). Trees are exclusive to #nature. Everybody else is fair game. Some nouns are exclusive to late game / bosses.



DISCUSSION:


```