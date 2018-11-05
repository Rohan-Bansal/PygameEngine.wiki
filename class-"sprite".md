The class the allows sprite creation and movement.

Initialized every time a new sprite is created, in the following format:

```python
alien = sprite("alien.png", 400, 500)
# image, x, y
```

If the sprite is a background for the window, add the optional parameter:

```python
landscape = sprite("hills.png", 0, 0, True)
#image, x, y, background
```

### Functions

`def setHP(self, number)`
- if the sprite is a character, the user may set the hit points
- to decrease or increase, use the actual variable: `sprite.hp += 1`

`def modifyImage(self, image)`
- modify the sprite's image to change the look

`def hide(self)`
- hide the sprite from view

`def show(self)`
- show the sprite from hidden view

`def update(self)`
- update sprite edge positions
- blit the sprite to the screen

`def inBorder(self)` W.I.P.
- If the sprite is inside the window borders, return `true`

`def collide(self, otherSprite)`
- If the sprite overlaps another one, return `true`

`def destroy(self)`
- delete the sprite variable

`def moveUp(self, speed)`, `def moveDown(self, speed)`, `def moveLeft(self, speed)`, `def moveRight(self, speed)`
- move the sprite in the respective direction at the speed specified

### Variables

`self.x`, `self.y`
- sprite coordinates

`self.visible`
- visibility of the sprite

`self.main`
- image and rect of the sprite

`self.width`, `self.height`
- width and height of the sprite, integers

`self.edgeLeft`, `self.edgeRight`, `self.edgeTop`, `self.edgeBottom`
- coordinates of the edges of the sprite rect

`self.HP`
- optional hit points variable




