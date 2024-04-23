# Boiler plate / setting up
```C++
initalize(char* consoleTitle, int width, int height, int fontWidth, int fontHeight, int colorFront, int colorBack) 
```

Function starts ACRE and initializes the console window. This should be the first thing called.
All of the parameter values can be ```Default```, which will set them to the pre-defined values.

* consoleTitle - a string for the console title to be. (the text in the bar)
* width - how many characters / letters wide for the console to be.
* height - how many characters / letters tall for the console to be.
* fontWidth - how many pixels wide each character should be on the screen.
* fontHeight - how many pixels tall each character should be on the screen.
* colorFront - the default color for the foreground of the screen to be.
* colorFront - the default color for the background of the screen to be.

***

```C++
render(bool clearScreen)
```

Most taxing function, puts everything onto the screen. without calling this, you wont see anything.

* clearScreen - whether the screens memory should be cleared after rendering. if you want to draw new things to the screen each time,
then clearing the screen afterwards makes sense. if you would like each render to add things to the screen, and leave the things already there, than set to false.

# Drawing Functions
_Note: The (x,y) coordinates for these functions start in the upper left corner and move down to the bottom right corner.
Meaning: (0,0) is the top left, and (width, height), is the bottom right._

```C++
drawPixel(int x, int y, int color)
```

* x - the X coordinate on the screen to draw the pixel.
* y - the Y coordinate on the screen to draw the pixel.
* color - the color to draw the pixel. See _colors_ for more info.
* Returns: Returns a ```Point``` of where it was drawn.

***
```C++
drawChar(int x, int y, char character, short color)
```
```C++
drawRect(int xStart, int yStart, int xEnd, int yEnd, short color)
```

```C++
drawRectFilled(int xStart, int yStart, int xEnd, int yEnd, short color)
```

```C++
drawCircle(int x, int y, int radius, short color)
```

```C++
drawCircleFilled(int x, int y, int radius, short color)
```

```C++
drawTriangle(int x1, int y1, int x2, int y2, int x3, int y3, short color)
```

```C++
drawTriangleFilled(int x1, int y1, int x2, int y2, int x3, int y3, short color)
```

```C++
drawLine(int xStart, int yStart, int xEnd, int yEnd, short color)
```

```C++
drawText(int x, int y, const char* text, Font fontType, short color)
```

```C++
drawNumber(int x, int y, double number, Font fontType, short color)
```

```C++
drawArea(int x, int y, Area areaToDraw)
```

```C++
drawPartialArea(int x, int y, Area areaToDraw, int startAreaX, int startAreaY, int endAreaX, int endAreaY)
```




