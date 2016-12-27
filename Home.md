# **Welcome to the GOL** (Game Of Life) **wiki!**

***

## Contents:
What is "Game Of Life"?

## **What the program does:**
Did you ever think about artificial life?
Maybe you should do now cause the possibilities are amazing!

Let me explain the main idea of "Conway's Game Of Life" (1970).
Imagine a grid made out of tiles we call "cells".
A cell can either be dead or alive and can be born, or if it is alive, die.
The basic rules are:
- Every cell got exactly 8 neighbors around it.
- A cell dies by isolation if there is only one or no neighbor around it.
- A cell will be born if there are exactly 3 neighbors.
- A cell will die by overpopulation if it has got more than 3 neighbors (4 - 8).
- Nothing will happen to the cell if there are exactly 2 neighbors.

Now that you know the basic rules created by conway,
you may ask yourself: "What if I gonna change the rules?".

This question is exactly the one I asked myself and that's why i build this simple
but really effective simulator (easy to understand but powerfull as ... you know what :smile:).

### Starting the program the first time
So the first time you start the program, you will see 9 squares (which are buttons)
in the middle of the window. And by the way lots of bubbles in the background which are funny to watch.
Well,.. what you can do now is change those rules by clicking them.

### Colored buttons in the middle of the window and their meaning
The number you can see written on the square represents the number of neighbors of a cell.
If the button is colored red, the cell will die if it has got that many neighbors.
If the color is white, nothing will happen to the cell
and green shows that the cell will be born if it's not already alive.