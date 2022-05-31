## What is ACRE?
ACRE stands for AMZG Console Render Engine, that's what it is. its a way to bridge the gap between console applications, and window applications. everything in the engine is designed to be as intuitive as possible. its usage is for games, but could also be used to enhance the console. for example, colors and speed.

## Where to get documentation?
First things first, every release comes with a demo program, using the engine to make a game. further on in this wiki is documentation for every function.

## How does it work?
The engine works by allocating 3 buffers, colorFront, colorBack, and the final buffer. since ACRE uses the console, each character has a foreground color - colorFront, and a background color - colorBack. Some of the smarter functions require only 1 color parameter, but all the system functions (sys) need a colorFront, and a colorBack.

Every time a drawing function is called, it just puts colors into the color buffers. all the colors are an xterm color which means its between 0-255. and when you specify a rgb color, it gets converted to xterm colors. thats why colors arent always as accurate as you would like.

When render is called, it takes the data of colorFront, and colorBack, and turns it all into a string, stored in the third buffer. and that buffer gets drawn on the screen using writeConsole. the way it turns this into a string is with ANSI escape sequences. which are (as the name implies) a sequence of characters, that tell windows what color to make something. 
read more: https://en.wikipedia.org/wiki/ANSI_escape_code