The main function of the engine that runs all the code.

```python

alien = sprite("alien.png", 20, 20)
ship = sprite("ship.png", 500, 700)
backgroundSprite = sprite("space.jpg", 0, 0, True)

while True:
    gameLoop(backgroundSprite)
```

For each loop, the function:

1. fills in the background sprite or color (backgroundSprite can be replaced by a color name)
2. checks if the user quits the application
3. updates all the sprite coordinates on the screen
4. updates all the text coordinates on the screen
5. refreshes the list of keys that are currently pressed
6. updates the mouse coordinates
7. ticks the clock (fps - frames per second)
