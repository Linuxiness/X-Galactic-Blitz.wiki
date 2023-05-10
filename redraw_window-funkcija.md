The function `redraw_window` takes four parameters: `WIN`, `BG`, `scroll`, and `tiles`. 


-----
## Scrollable background 

`WIN` is a Pygame window object that is used to display game elements such as text and images. `BG` is an image representing the game's background. `scroll` is an integer value that determines how much the background should scroll vertically, and `tiles` is an integer value that determines the number of tiles (copies) of the background image that should be displayed.



Function uses a loop to draw multiple copies of the background image, each offset vertically by the `scroll` value. The loop continues until the specified number of `tiles` has been drawn.

After drawing the background, the function draws text labels for the player's current level and number of lives. The labels are created using a Pygame font object called `main_font`, and are displayed using `WIN.blit()`.


------------


Next, the function draws all of the enemies in a list called `enemies` using a for loop. Each enemy is drawn using the `enemy.draw()` method.

The player is then drawn using the `player.draw()` method.

If the player has lost the game (a boolean value called `lost` is True), a "YOU LOST!" label is created and displayed in the center of the screen.

Finally, the function updates the display using `pygame.display.update()`, and returns the updated `scroll` value. The `scroll` value is used to keep track of how much the background should scroll on the next frame of the game.