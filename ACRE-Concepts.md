# What is this page?
this page contains ACRE ideas, such as Spaces, Centering, key input, etc.

# What is a Space?
Well as the name suggests, its a space. A space contains two points, and their x, y, value. those are called: startX, startY, endX, endY. The start point, is always going to be the one in the upper left corner. Every drawing function returns a Space.

The usage of a Space, is to calculate offset simply. say you are making a drawing pad, and you want everything to be drawn on the drawing pad, but you also want to move the drawing pad itself, instead of making every function calculate the offset to draw on the screen, you can just make the drawing pad a Space. And as you move the space, everything moves along with it. Spaces allow you to decide what surface to draw something on.

The common space used, is the Screen Space, which is just the space of the console window itself. and that's the Space specified by the smart drawing functions. But in the sys functions, you need to supply the space yourself.

# How do you center things?
To center something -anything, you replace the start of with the keyword 'Centered', and then (sometimes), the length of the object, in the place of the end. in the case of a rectangle. its defined as drawRect(int xStart, int yStart, int xEnd, int yEnd, int color). say you want the rectangle 10 wide, 15 high, and in the top middle of the screen. You would call: drawRect(Centered, 0, 10, 15, color). for xStart, you put in centered, for yStart you dont, since you just want a real value (top of the screen, therefore 0). you supply 10, for xEnd, as the width, and then the end point of y, which is 15.

In The case of text, if you want to center it completely, you just replace the x, and y, with Centered, and the function handles the rest.

When you center something, you are only centering it on the Space its on. whether thats the Screen, or another Space.