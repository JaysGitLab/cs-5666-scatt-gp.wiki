From client:
* int getSpriteCount() - how many sprites are there
* String[] getSpriteNames() - each sprite has a unique name
* int getScriptCountForSprite(String spriteName) - each sprite can have a number of scripts

From JSON:
* objName: Stage (the backgrounds for the project)
  * variables (made by student to store information, but only list those used/present for stage. Gives name of variable, value on initial, and isPersistent which I have only seen as false)
  * lists
  * scripts (only for the stages)
  * scriptComments (displays message at the end of each list)
  * sounds (only for the stages, each has their own soundID)
  * costumes (only for the stages, each has their own baseLayerID)
* children (sprites, must have objName but doesn't have to contain all the other fields)
  * objName (starts off each sprites section)
  * variables (listed under each sprit where they are defined)
  * lists 
  * scripts (only for the sprites)
  * scriptComments (under each sprite)
  * sounds (only for the sprites)
  * costumes (only for the sprites)
* info (not always in same order)
  * scriptCount (overall)
  * projectID (may be helpful later, such as to tell projects apart if they have same names)
  * spriteCount (overall)

Notes:
Does not handle special characters well. The project I downloaded was in a different language and the file turned them into crazy symbols for names. Everything else worked and displayed fine though.