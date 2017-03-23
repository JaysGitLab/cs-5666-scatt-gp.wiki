From client:
* int getSpriteCount() - how many sprites are there
* String[] getSpriteNames() - each sprite has a unique name
* int getScriptCountForSprite(String spriteName) - each sprite can have a number of scripts

From JSON:
* objName: Stage
* variables
* sounds
* costumes
* children (sprites)
  * objName
  * variables
  * lists 
  * scripts
  * scriptComments
  * sounds
  * costumes
* info
  * scriptCount
  * spriteCount
