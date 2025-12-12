The vga_driver module produces the timing signals required to display graphics on a standard 640×480 VGA monitor. It generates the horizontal and vertical synchronization pulses, maintains counters for the current pixel coordinates on the screen, and identifies when the display is within its active region. These pixel coordinates are shared with the graphical submodules, which determine what content should be drawn at each position.

This VGA driver used was created by Peter Jamieson. We got the code from the files section of the canvas page.
