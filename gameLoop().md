The main function of the engine that runs all the code.

```python

import AppEngine
from AppEngine import *

alien = sprite("alien.png", 20, 20)
ship = sprite("ship.png", 500, 700)
backgroundSprite = sprite("space.jpg", 0, 0, True)

enemyList = []
xPos = 30
yPos = 30

def spawnEnemy(amount):
    global xPos, yPos
    for x in range(amount):
        enemyList.append(sprite("Enemy.png", xPos, yPos))
        if xPos >= 940:
            xPos = 30
            yPos += 40
        else:
            xPos += 70

spawnEnemy(28)

while True:

    if (kb.activeKeys[K_a] or kb.activeKeys[K_LEFT]):
        ship.moveLeft(5)
    if (kb.activeKeys[K_d] or kb.activeKeys[K_RIGHT]):
        ship.moveRight(5)

    gameLoop(backgroundSprite)
```

The above code results in the introduction to Space Invaders:

![Space Invaders](https://github.com/Rohan-Bansal/PygameEngine/blob/master/images/SpaceInvaders.png)

For each loop, the function:

1. fills in the background sprite or color (backgroundSprite can be replaced by a color name)
2. checks if the user quits the application
3. updates all the sprite coordinates on the screen
4. updates all the text coordinates on the screen
5. refreshes the list of keys that are currently pressed
6. updates the mouse coordinates
7. ticks the clock (fps - frames per second)
