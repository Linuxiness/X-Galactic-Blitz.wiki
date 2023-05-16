[Lepše struktuirana docs](https://x-galaxtic-blitz.gitbook.io/x-galactic-blitz/)

## Classes<br>
[Ship](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#ship)<br>
[Player](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#player)<br>
[Enemy](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#enemy)<br>



## Functions<br>
[Collisions](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#collisions)<br>
[Collision function](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#collide-function)<br>
[Background music](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#background-music)<br>
[uklanjanje karaktera s labela](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#uklanjanje-karaktera-s-labela)<br>
<br>
[main()](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#main)<br>
[main(), code snippet, check lives func.](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#main-code-snippet-check-lives-func)<br>

[main_menu](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#main_menu)<br>

[redraw_window funkcija](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#redraw_window-funkcija)


## Other<br>
[words file](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#words-file)<br>


------------------------------

# Ship
### Class Ship

Ship Parent class to inherit player and enemy ship class

------------------------------

# Player
### class Player
Player Ship class which inherits from Ship class


1. The line of code `self.mask = pygame.mask.from_surface(self.ship_img)` creates a collision mask for the enemy ship based on its image. A collision mask is a `Mask` object that is used to detect collisions between two objects in a game. The `from_surface` method of the `pygame.mask` module creates a `Mask` object from a given image `Surface`.

------------------------------

# Enemy
### class Enemy

Enemy ship class which inherits from ship class<br><br>

The line of code `self.mask = pygame.mask.from_surface(self.ship_img)` creates a collision mask for the enemy ship based on its image. A collision mask is a `Mask` object that is used to detect collisions between two objects in a game. The `from_surface` method of the `pygame.mask` module creates a `Mask` object from a given image `Surface`.



------------------------------

# Collisions
Function Collisions

Funkcija za detekciju collisions
Posto su enemy i player objekti, mi prosleđujemo: `collide(enemy, player)`, sto znaci, da je prvi objekat `enemy` ship, drugi objekat `player` ship


------------------------------

# Collide function
### Funkcija za detekciju collisions

[permalink](https://github.com/Linuxiness/X-Galactic-Blitz/blob/1b124be56e7bf5720539eeb79b8247764bb82349/main.py#L207C1-L210)

```
def collide(obj1, obj2):
offset_x = obj2.x - obj1.x
offset_y = obj2.y - obj1.y
return obj1.mask.overlap(obj2.mask, (offset_x, offset_y)) != None

```


znaci, posto su enemy i player objekti, mi prosleđujemo: collide(enemy, player), sto znaci, da je prvi objekat enemy ship, drugi objekat player ship (ti naravno, gubis lives, ako enemy predje liniju ispod ekrana).


Calculate the offset between the positions of the two objects in the x and y directions. The offset is the difference between the x and y coordinates of obj2 and obj1, respectively.
Call the overlap method of the collision mask of obj1 with the collision mask of obj2 as its argument. The overlap method returns a pygame.Rect object representing the overlapping area of the two masks, or None if the masks don't overlap.
If the return value is not None, it means that the two objects have collided, so the function returns True. Otherwise, it returns False.

------------------------------

# Background music

Functions to Manage Background music

Load and start background music<br>
`background_music()`

<br>

Stop background music<br>
```stop_music()```

------------------------------

# uklanjanje karaktera s labela
### funkcija da skloni karakter sa label-a


funkcija da skloni karakter sa label-a
input parametara je: keymap[event.key], enemies
keymap[event.key] - vrednost iz dictionary za taj key - dobija samo value ! enemies - enemies lista (koju on menja direktno.. jer je po referenci.. )

------------------------------

# main()
### glavni dio funkcionalnosti

- Glavni dio funkcionalnosti, koji pokreće aplikaciju i sve njene funkcije (main loop... )



### provera, da li imamo dovoljno zivota, da nastavimo igrati.

objasnjenje u `main() `za code snippet: 
```

 # provera, da li imamo dovoljno zivota, da nastavimo igrati. 
    if lives <= 0:
        lost = True  
        stop_music()
        scrolling = 0
        lost_count += 1
    if lost:
        if lost_count > FPS*3:
            run = False
        else:
            continue


```


------------------------------

# main(), code snippet, check lives func.
#### provera, da li imamo dovoljno zivota, da nastavimo igrati.
Check if the number of remaining lives is less than or equal to 0. If it is, set the lost variable to True, which indicates that the game has been lost. Also, increment the lost_count variable by 1.



- Ako je igra izgubljena jer nema vise zivota, onda u sledeci if case (odmah posle ovog, ne ceka sledeci loop), on ce da proveri da li je lost varijable True. ako jeste, onda, ce da proveri, da li je igra izgubljena duze od 3 sekundi (znaci, lost_count ce da se povecava, dok ne dodje do 3 sekundi.. ). i onda run varijabla ce se stavit na False. sto ce halt-ovati main loop (zato sto u sami while loop stoji: while run: , sto znaci, da while petlja izvrsava, dokle god, je run True.. sto u ovaj slucaj, pri sledecoj iteraciji za while petlju, nece biti True, i igra ce se zaustaviti)


- I takodje, ako smo izgubili, varijabla lost ce biti na True, i time ce se zaustaviti sve sto se kretalo, i nece moci da se krece nista vise.<br>
       - I ovaj dio, ce da se execute i prikaze, kada se igra izgubi ! i time zavrsavajuci igru.. to je to.. 
```                   
# IF WE LOSE
if lost:
    lost_label = main_font.render("YOU LOST!", 1, (255,255,255)) # da kreira label
    WIN.blit(lost_label, ((WIDTH-lost_label.get_width())//2, (HEIGHT-lost_label.get_height())//2)) # i da ga prikaze na ekranu

```


------------------------------

# Main_menu
### launch screen

Prva funkcija koja se pokreće, spawnuje main() (main loop programa), restartuje main loop kada se završi igra

------------------------------

# redraw_window funkcija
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


------------------------------

# words file
`./words.py` je za svu listu riječi koje on shuffle.

