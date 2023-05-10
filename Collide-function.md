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

