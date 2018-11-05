A class that allows the user to easily blit text to the screen.

The class is not already initialized, as each instance is its own text.

For example:
```python
hello = text("Hello World", 40, orange, 400, 500)
# string, size, color, x, y
```

### Functions

`def hide(self)`
- Hides the text from the screen

`def show(self)`
- Shows the text after being hidden

`def update(self)`
- Blits the text to the screen if `visible` is true

`def changeText(self, stringInput, colorInput)`
- changes the text instance so that the string or color is different

`def destroy(self)`
- deletes the text variable


