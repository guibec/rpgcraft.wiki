## Goals Purpose
  * To establish a baseline of the game engine's technical competence.
  * To strike a balance between early rapid iteration and reducing long-tail development costs
  * To enable continued rapid-iteration environment even after scale of project as increased significantly
  
-----------
### 1. Strong script framework so that gameplay remains managable by small team even as complexity grows.  This includes sub-items:

  * language syntax that enables rapid iteration but also avoids horrible bugs when you typo a variable name
      * OO-style languages are generally bad for rapid iteration
      * C#   - fast compile times but too much OO structure and red-tape
	  * lua  - global variable assignment rules make for dangerous difficult-to-track bugs
	     * These problems in lua can be resolved using global var detection and linting.

  * hot reloading  (on-the-fly)
      * critical to enabling rapid iteration
	  * reduces dependence on authoring debug UI and integrated tooling

  * Decent-enough debugging tools
      * Visual Studio editor integration
		 * click output log to go to error
		 * automatically reload modified scripts on Ctrl+S
      * object/table inspection
      * assertion checking
      * _script breakpoints would be nice, but not required_
    
-------------
### 2. Efficient memory design of Tile Map

  * 80/20 rule: vast majority of game overhead will be spent reading, processing, and updating environment states of the tile map
	 * lots of dynamic elements such as aging landscapes, pathfinding MOBs, lighting effects, etc
     * Time spent early ensuring optimal tile map means less time spent fighting with mobs/scripts/etc efficiency during dev
     * performance will become exponentially more important when adding 8 network players into the mix!
	    * _(assuming server/client model, which is not set in stone but generally preferred)_

  * Quick summary: Tile Map as flat 2D C-style array (POD)

