### Top_Module.v     
The Top_Module.v file serves as the core of the entire design, containing the game’s main finite-state machine (FSM) and instantiating all supporting modules. It manages the four major game states—Start Screen, Gameplay, Wave Cleared, and Game Over. As well as transitions between them based on switch inputs from the DE1-SoC board. For example, SW[5] begins the game, SW[6] advances to the next level after a wave is cleared, and SW[7] resets the game to the start state. The Top Module also tracks the player's score and remaining lives, determines when a level must reset due to an enemy reaching the bottom of the screen, and increases enemy movement speed each time a level is cleared. Because it exchanges position, color, scoring, and status signals with other modules, it synchronizes all gameplay activity and prepares pixel outputs for the VGA driver.

***
### enemy_grid.v     
The enemy_grid.v module manages the generation, movement, and status of the entire enemy horde. It creates the grid of enemys, tracks whether each enemy is alive or dead, and determines how they move horizontally and vertically. The module also ensures that gameplay behaves correctly when rows or columns are destroyed. For example, the horde only changes direction when a living enemy reaches a screen boundary (lines 73 - 91), and the player only loses a life when a living enemy descends past the bottom threshold (Lines 108 - 117). This module also detects collisions with player bullets, determines the point value of each enemy type, assigns colors, updates the grid after kills, and calculates the total score earned during each wave. Lines 229 - 269 control the killing of an enemy when shot and updating its “dead” bit. This module controls the color of each of the enemies on lines 273 - 313. Finally, this module controls the score created each wave by the number of enemies killed in lines 316 - 522.

***
### player.v      
The player module handles all functionality related to the movement, firing, and on-screen rendering of the user-controlled ship. It maintains internal registers that store the "ship’s" position, bullet coordinates, and bullet movement timing. A small state machine governs the shooting process, allowing bullets to be spawned, travel upward, and reset when they collide or leave the screen. Player movement is controlled through KEY inputs, with a configurable delay used to regulate movement speed. The bullet speed has the ability to increase tremendously for testing purposes. This is done by flipping SW[9]. This is implemented on lines 100 - 108 and 123 - 126. The color of the player and the bullet are decided in lines 145 - 151.
The bullet FSM (Lines 46-66 & 100-113) was adapted from GitHub user, aaronshappell's DE1SpaceInvaders project.

***
### seven_segment.v    
This module simply takes the number its given and displays it onto the corresponding seven segment hex display.     

***
### five_decimal_vals.v      
The five_decimal_vals module performs the conversion of the binary score value produced by the game logic into six individual decimal digits suitable for output on the DE1-SoC’s seven segment hex displays. Inside the module, the 20-bit input value is decomposed into the ones, tens, hundreds, thousands, ten-thousands, and hundred-thousands places using a series of division and modulus operations. These extracted 4-bit digits are generated combinationally and then passed into six instances of the seven_segment decoder module.

***
### vga_driver.v      
The vga_driver module produces the timing signals required to display graphics on a standard 640×480 VGA monitor. It generates the horizontal and vertical synchronization pulses, maintains counters for the current pixel coordinates on the screen, and identifies when the display is within its active region. These pixel coordinates are shared with the graphical submodules, which determine what content should be drawn at each position.
This VGA driver used was created by Peter Jamieson. Files for the VGA driver were available from the files section of the ECE287 canvas page.

