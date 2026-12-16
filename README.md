# Before We Start

Pygame draws the character to the screen, but at first this only happens conceptually/in memory. By default, we still need to make the character actually appear in the window. What can we do for that, and how do we make it show up on our screen?

# Rendering

As I said, Pygame does not immediately show every change we make. It performs the calculations, but to actually see the result — for example, to see the player move inside the window — we need:

```python
pygame.display.flip()
```

So this becomes our golden rule: **calculations first, then rendering/display update**.

# Basic Structure

```python
import pygame

pygame.init()
win = pygame.display.set_mode((800, 800))

run = True
while run:
    for ev in pygame.event.get():
        if ev.type == pygame.QUIT:
            run = False

pygame.quit()
```

# Explanation

First, we import `pygame` so we can use it. Then we call `pygame.init()` to initialize everything properly. Next, we create a window called `win` with the size `800x800`.

After that, we create a loop that keeps running while `run` is `True`. Inside it, a `for` loop receives the user’s input events. If the user closes the window using the X button, we set `run = False`, which stops the loop.

When the loop ends, `pygame.quit()` runs and closes the game/window. Since `pygame.quit()` is placed after the loop, it executes once the loop is finished.
