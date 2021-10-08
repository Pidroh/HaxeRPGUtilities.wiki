# TODO
```
- use generate in procedural to create array of procedural units for the areas
- use area nouns + prefix to generate area names
- make model have a "area changed this frame" bool
- have main read the area changed this frame bool and react by recalculating enemy name by using a random predictable method (always generates same enemy for the same area), get a random enemy name and use area prefix to show enemy name
- list more tasks for other events

- game is really hard to understand take a look at similar games for inspiration on timing, necessary interactions, etc
- enemy spawn time - no enemy when changing areas, takes a while for them to appear. Also some time between enemies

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
 Brave Ball: organize feedback from feedback friday
 Brave Ball: https://www.reddit.com/r/IndieGaming/comments/q30wsi/someones_in_a_bad_mood/ I really like conversations like this mid battle

 Marketing: migrate to places with more players and less devs? Maybe later on once the build is up and people can play. Then you can maybe reduce the updates to Tigsource?
 - When to reply to people?? Should be included in the tasks I think. Maybe three times a week with other task stuff?

HRPG
- shimegiri daiji
- change battle mechanism to be speed based
- see if ATB bars add or subtract from the experience
- button to go straight to latest area

```