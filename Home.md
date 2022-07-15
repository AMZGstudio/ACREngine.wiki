## What is ACRE?
ACRE stands for AMZG Console Render Engine, that's what it is. its a way to bridge the gap between console applications, and window applications. everything in the engine is designed to be as intuitive as possible. its usage is for games, but could also be used to enhance the console. for example, colors and speed.

## Where to get documentation?
First things first, every release comes with a demo program, which you can look at, to understand ways to use ACRE. Further on in this wiki is documentation for every function.

## How to use ACRE?
The general way to use ACRE, is to define ACRE_START, and include the header file. Then in your main function, call initalize() (see function documentation). After that, you would open a while loop, and at the end of the loop call render(). This while loop, is your game loop. When you want to draw to the screen, you are given two options: calling the normal drawing functions, (drawPoint, drawRect, drawLine, etc.), or using the advanced functions, (sysDrawPoint, sysDrawRect, sysDrawLine, etc). internally, these are the functions called by drawPoint, drawRect, etc. but contain more parameters, and can be confusing, as it has things like a 'Space'. The sys stands for system, since these are the ones used by the system.

## How does it work?
The engine works by allocating 4 buffers, colorFront, colorBack, screenBuffer, and the final buffer. since ACRE uses the console, each character has a foreground color - colorFront, and a background color - colorBack, and the character itself in screenBuffer. Some of the smarter functions require only 1 color parameter, but all the system functions (sys) need a colorFront, and a colorBack.

Every time a drawing function is called, it just puts colors into the color buffers. all the colors are an xterm color which means its between 0-255. and when you specify a rgb color, it gets converted to xterm colors. thats why colors arent always as accurate as you would like.

When render is called, it takes the data of colorFront, colorBack, and screenBuffer, and turns it all into a very long string (hundreds of characters), and stores it in the 4th buffer. That buffer gets drawn on the screen using writeConsole(). The way that colors get converted into a string is with ANSI escape sequences. which are (as the name implies) a sequence of characters, that tell windows what color to make something. 
read more: https://en.wikipedia.org/wiki/ANSI_escape_code