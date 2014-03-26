So, after my disappointment with microtiles, I've had to rethink how I want to draw maps. The next attempt will involve geomorphs, but I truthfully hate the consistency of their connectors. So, how do I get around that? Lets try a simple exercise.

A standard geomorphy tile  has four sides, each with two connectors. They work because there's consistency- you can rely on each tile to have those connectors in exactly the same spots- every tile can be rotated four times and still line up with any side of any tile.

That's pretty standard., so how can we make it more exciting? what if "no connectors" was also an option? Four sides with a binary "on/off" setting gives us 16 possible configurations- 0000 through 1111. If we allow rotations (0101 is the same as (1010), that gets us down to 6 tile styles with 4 possible rotations (0, 90,180, and 270 degrees of rotation), which can be represented from 00 to 11.

Tile 


Ergo, we can represent any tile in any configuration with 3 bits for tileID, and 2 bits for rotation.

Now that I've worked out the math, lets talk implementation.

say we have a 4x4 grid of tiles.

    # # # #      0 1 2 3
    # # # #  or  4 5 6 7
    # # # #      8 9 A B
    # # # #      C D E F

How do we select which tiles have blank sides? The obvious choice is to have the outer walls be flat, and we'll come back to that. First lets throw all of our tiles into an array and shuffle it:

    [ A, 3, 6, 7, C, 2, 1, E, 4, 5, 8, B, F, 9, D, 0 ]

With each tile, we check to see if it's neighbors have been defined:

* *A* - A is in the center of the grid and has no neighbors defined. Since no decisions have been made, we give is a blank top and left side, leaving  the right and bottom open, which translates to a tile type 3 with 1 rotation.
* *3* - 3 is in the corner of the grid and has no neighbors defined. since it has no top or right neighbor, we'll mark them as blank on the top and right, leaving us to make a choice on left and bottom. We'll end with blank on the top, left and right, leaving the bottom open and letting us use tile 2 with a rotation of 2.
* *6* - 6 is in the center of the grid again and has one neighbor(A) already defined. We look at A and see it's blank on the top, meaning 6 must be blank on the bottom. We're free to be random on the other three sides, leaving us with a blank and top and bottom blank, with left and right open. Type 4, rotation 1
* *7* - 7 is on the side of the grid and has two neighbors defined. Right is blank from edge, 3 forces the top to be open, and 6 forces the left to be open. From here we decide on the bottom, and leave it closed. Type 3, rotation of 3.
* *C* - C is in the bottom corner. The left and bottom are already closed and we flip and decide the other two sides are closed as well-  This uses a type 1 tile. (could either be solid wall or a secret room!)
* *2* - 2 is on the side of the grid and has two defined neighbors; Top, right and bottom are solid. We decided to leave the left open. Type 2, rotation of 3
* *1* - 1 is on the side of the grid and has one defined neighbor; Top, is solid, right is open. We decided to leave the left open. Type 2, rotation of 3
* *E* - 1 is on the side of the grid and has two defined neighbors; 

--Top, is solid, right is open. We decided to leave the left open. Type 2, rotation of 3
