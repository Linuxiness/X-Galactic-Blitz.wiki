[Lepše struktuirana docs](https://x-galaxtic-blitz.gitbook.io/x-galactic-blitz/)

## Classes<br>
[Ship](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#ship)<br>
[Player](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#player)<br>
[Enemy](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#enemy)<br>



## Functions<br>
[Collisions](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#collisions)<br>
[Collision function](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#collide-function)<br>
[Background music](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#background-music)<br>
[uklanjanje karaktera s labela](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#uklanjanje-karaktera-s-labela)<br>
<br>
[main()](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#main)<br>
[main(), code snippet, check lives func.](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#main-code-snippet-check-lives-func)<br>

[main_menu](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#main_menu)<br>

[redraw_window funkcija](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#redraw_window-funkcija)


## Other<br>
[words file](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#words-file)<br>


------------------------------

# Ship
### Class Ship

Ship Roditeljska klasa odakle klase Player i Enemy mogu nasleđivati ovu klasu (Ship)

------------------------------

# Player
### class Player
Player ship klasa koja nasleđuje iz klase Ship

1. Linija koda `self.mask = pygame.mask.from_surface(self.ship_img)` stvara collision mask za enemy ship na osnovu svoje slike. Collision mask je `Mask` objekat koji se koristi za otkrivanje sudara između dva objekta u igri.  `from_surface` metod od `pygame.mask` modula kreira `Mask` objekat od datog  image `Surface`.

------------------------------

# Enemy
### class Enemy

Enemy ship klasa koja nasleđuje iz klase Ship<br><br>

Linija koda `self.mask = pygame.mask.from_surface(self.ship_img)` stvara collision mask za enemy ship na osnovu svoje slike. Collision mask je `Mask` objekat koji se koristi za otkrivanje sudara između dva objekta u igri.  `from_surface` metod od `pygame.mask` modula kreira `Mask` objekat od datog  image `Surface`.



------------------------------

# Collisions
Funkcija Collisions

Funkcija za detekciju sudara. 
Pošto su enemy i player objekti, mi prosleđujemo: `collide(enemy, player)`, sto znaci, da je prvi objekat enemy ship, drugi objekat `player` ship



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

Znači, pošto su `enemy` i `player` objekti, mi prosleđujemo: `collide(enemy, player)`, sto znaci, da je prvi objekat `enemy ship`, drugi objekat `player ship` (ti naravno, gubis lives, ako enemy predje liniju ispod ekrana).


Izračunaj `offset` između pozicija dva objekta u x i y pravcima. `Offset` je razlika između x i y koordinata od obj2 i obj1. Pozovi `overlap` metod od `collision mask` od obj1 sa `collision mask` od obj2 kao svoj argument. `overlap` metoda vraća `pygame.Rect` objekat koji predstavlja oblast preklapanja dve maske, ili `None` ako se maske ne preklapaju. Ako povratna vrednost nije `None`, to znači da su se dva objekta sudarila, pa funkcija vraća `True`. U suprotnom, vraća se `False`.



------------------------------

# Background music

Funkcije za upravljanje muzikom u pozadini

Učitajte i pokrenite muziku u pozadini<br>
`background_music()`

<br>

Zaustavite muziku u pozadini<br>
```stop_music()```

------------------------------

# uklanjanje karaktera s labela

### funkcija da skloni karakter sa label-a


Funkcija da skloni karakter sa label-a<br>
input parametara je: `keymap[event.key], enemies`<br>
`keymap[event.key]` - vrednost iz dictionary za taj key - dobija samo `value` ! <br>
`enemies` - enemies lista (koju on menja direktno.. jer je po referenci.. )<br>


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
Proveri da li je broj preostalih života manji ili jednak 0. Ako jeste, podesi `lost` varijablu na True, što ukazuje da je igra izgubljena. Takođe, povećaj  `lost_count` varijablu za 1.<br><br>



- Ako je igra izgubljena jer nema vise zivota, onda u sledeci `if` case (odmah posle ovog, ne ceka sledeci loop), on ce da proveri da li je `lost` varijable `True`. ako jeste, onda, ce da proveri, da li je igra izgubljena duze od 3 sekundi (znaci, `lost_count` ce da se povecava, dok ne dodje do 3 sekundi.. ). i onda `run` varijabla ce se stavit na `False`. sto ce _halt-ovati_ main loop (zato sto u sami `while` loop stoji: `while run:` , sto znaci, da while petlja izvrsava, dokle god, je `run True..` sto u ovaj slucaj, pri sledecoj iteraciji zaustaviti)<br><br>


- I takodje, ako smo izgubili, varijabla `lost` ce biti na `True`, i time ce se zaustaviti sve sto se kretalo, i nece moci da se krece nista vise.<br>
- I ovaj dio, ce da se izvrši, pokrene, (execute) i prikaze, kada se igra izgubi ! i time zavrsavajuci igru.. to je to.. <br>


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
Funkcija `redraw_window` uzima četiri parametra: `WIN`, `BG`, `scroll`, i `tiles`.


-----
## Scrollable background 

`WIN` je Pygame prozorski objekat koji se koristi za prikaz elemenata igre kao što su tekst i slike.<br>
`BG` je slika koja predstavlja pozadinu igre. <br>
`scroll` je celobrojna vrednost koja određuje koliko pozadina treba da se pomera vertikalno, i tiles je celobrojna vrednost koja određuje broj pločica (kopija) pozadinske slike koja treba da se prikaže.<br>
Funkcija koristi petlju za crtanje više kopija pozadinske slike, vertikalno za vrednost `scroll` varijable. Petlja se nastavlja sve dok se ne nacrta (draw) određeni (specified) broj `tiles`.  <br>
Nakon crtanja pozadine, funkcija crta tekstualne oznake za trenutni nivo igrača i broj života. Oznake se kreiraju korišćenjem Pygame font objekta pod nazivom  `main_font`, i prikazuju se pomoću `WIN.blit()`.<br><br>



------------


Zatim, funkcija crta sve neprijatelje na listi pod nazivom `enemies` korišćenjem for petlje. Svaki neprijatelj je nacrtan (drawn) pomoću  `enemy.draw() metode.`<br>
Player se zatim crta pomoću `player.draw()` metodom.<br>
Ako je igrač izgubio igru ( boolean vrednost pod nazivom `lost` je True), “YOU LOST!” label je napravljen  i prikazan u centru ekrana.<br>
Konačno, funkcija ažurira ekran koristeći `pygame.display.update()`, i vraća ažuriranu `scroll` vrednost.  `scroll` vrednost koristi se za praćenje koliko pozadina treba da se pomera na sledećem frejmu (frame)  igre.<br>


------------------------------

# words file
`./words.py` je za svu listu riječi koje on  meša (shuffle).

