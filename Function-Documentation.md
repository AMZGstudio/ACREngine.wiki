# Boiler plate / setting up
```initalize(char* consoleTitle, int width, int height, int fontWidth, int fontHeight, int colorFront, int colorBack)```

Function sets the console window to the correct dimensions, and does a bunch of behind the scenes things. should be the first thing called.
All of the parameter values can be 'Default' (without ''), which will set them to the pre-defined values.

* consoleTitle - a string for the console title to be. (the text in the bar)
* width - how many characters / letters wide for the console to be.
* height - how many characters / letters tall for the console to be.
* fontWidth - how many pixels wide each character should be on the screen.
* fontHeight - how many pixels tall each character should be on the screen.
* colorFront - the default color for the foreground of the screen to be.
* colorFront - the default color for the background of the screen to b.

```render(bool clearScreen)```

Most taxing function, puts everything onto the screen. without calling this, you wont see anything.

* clearScreen - whether the screens memory should be cleared after rendering. if you want to draw new things to the screen each time,
then clearing the screen afterwards makes sense. if you would like each render to add things to the screen, and leave the things already there, than set to false.

# Drawing Functions
```drawPixel()```


