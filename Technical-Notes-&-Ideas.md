* Player sprites and tiles are 32x32 so no need to put them in a dropbox folder, can just git commit directly (for now)  
* Running animation is 10 frames, played at 1.25 speed (12 frames)
* Diagram object inheritance BEFORE starting the code  
* Idea: load the world depending on where the protag is, so no loading screens  
* Group scene objects as one thing, run a check every few seconds to check its proximity to the player (if close enough, load things)  

* There should be a basic entity/sprite class that has a bunch of convenient methods associated with it, possibly including:  
  * hide() and show() - modify opacity of sprites so we don’t have to always keep a SpriteRenderer around in the class initialization and redo a ton of code
  * flash() - one of the cool aesthetics should be a multicolor, iridescent flash for a few frames, like Jesus mode in Samurai Gunn. Could play on power use, dodge, hit, whatever. Another use could be just toggling opacity of the character like Isaac when he gets hit
