# TODO
```
- call equipment view methods in main.hx
- Sword view for the sword in equipment tab
- Equip button for the sword
- Sword equipped increase attack power
- Can unequip the sword too
Has sword. Can equip and un-equip. Attack stat grows higher
## 0.03A DONE

- make retreat come after advance
- Should not show next area progress number, just bar is simpler
- maybe not show XP necessary for level up either

- use generate in procedural to create array of procedural units for the areas
- use area nouns + prefix to generate area names
- make model have a "area changed this frame" bool
- have main read the area changed this frame bool and react by recalculating enemy name by using a random predictable method (always generates same enemy for the same area), get a random enemy name and use area prefix to show enemy name
- add some kinda of player state on player battle view to show player is recovering (or healthy?)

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