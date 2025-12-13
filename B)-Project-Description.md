The final project for Miami University’s ECE 287 - Digital Systems Design involves creating a program to run on a Field Programmable Gate Array (FPGA) using Verilog Hardware Description Language (HDL). Students were tasked with selecting various projects in the realm of digital design (games, control circuits, calculators, etc.).     
 
We chose to create a basic version of Space Invaders for our project. In our program, the player is a small green square on the bottom of the screen. The player can move left and right as well as shoot lasers towards an incoming enemy “horde”. The enemies are worth different scores which are added up and displayed on the DE1’s segment displays.    
  
The player must destroy all enemies on the screen before proceeding to the next level. The player is given two lives to begin, a life is lost if the enemy horde descends all the way to the player (bottom of screen). The current level is reset when both lives are lost. The enemy moves left and right to the boundaries of the playfield. As the horde reaches the side boundary on both left and right, it will move down and increase movement speed.      

### The game has 4 states, outlined below.     
     
**Start State:** A blue screen which appears when the DE1-SoC is powered on and connected to a VGA monitor.     

**Level State:** Flipping SW[5] moves you to the level state, where the actual gameplay begins.     

**Wave Clear State:** If the player clears all enemies on the playfield, the game moves to a wave clear state. The player can move to the next level by flipping SW[6].      

**Game Over State:** If the player loses both lives, the program will enter a game over state. The player can flip SW[7] to go to the start state and begin playing again. Upon moving back to the start state, points will be reset to zero on the segment display.
