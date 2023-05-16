[Lepše struktuirana docs](https://x-galaxtic-blitz.gitbook.io/x-galactic-blitz/)

## Classes<br>
[Ship](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview#ship)<br>
[Player](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Player)<br>
[Enemy](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Enemy)<br>



## Functions<br>
[Collisions](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Collisions)<br>
[Collision function](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Collide-function)<br>
[Background music](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Background-music)<br>
[uklanjanje karaktera s labela](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/uklanjanje-karaktera-s-labela)<br>
<br>
[main()](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/main())<br>
[main(), code snippet, check lives func.](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/main(),-code-snippet,-check-lives-func.)<br>

[main_menu](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Main_menu)<br>

[redraw_window funkcija](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/redraw_window-funkcija)


## Other<br>
[words file](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/words-file)<br>


------------------------------

# Ship
### Class Ship

Ship Parent class to inherit player and enemy ship class


# Player
### class Player
Player Ship class which inherits from Ship class


1. The line of code `self.mask = pygame.mask.from_surface(self.ship_img)` creates a collision mask for the enemy ship based on its image. A collision mask is a `Mask` object that is used to detect collisions between two objects in a game. The `from_surface` method of the `pygame.mask` module creates a `Mask` object from a given image `Surface`.

