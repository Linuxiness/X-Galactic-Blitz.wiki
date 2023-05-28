[Lepše struktuirana docs](https://x-galaxtic-blitz.gitbook.io/x-galactic-blitz/)
## <a name="classes"></a>**Classes**
[Ship](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#ship) [Player](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#player) [Enemy](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#enemy)
## <a name="functions"></a>**Functions**
[Collisions](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#collisions) [Collision function](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#collide-function) [Background music](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#background-music) [uklanjanje karaktera s labela](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#uklanjanje-karaktera-s-labela)  [main()](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#main) [main(), code snippet, check lives func.](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#main-code-snippet-check-lives-func)

[main_menu](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#main_menu)

[redraw_window funkcija](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#redraw_window-funkcija)
## <a name="other"></a>**Other**
[words file](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Docs#words-file)

# <a name="ship"></a>**Ship**
### <a name="class-ship"></a>**Class Ship**
Ship Roditeljska klasa odakle klase Player i Enemy mogu nasleđivati ovu klasu (Ship)

# <a name="player"></a>**Player**
### <a name="class-player"></a>**class Player**
Player ship klasa koja nasleđuje iz klase Ship

1. Linija koda `self.mask = pygame.mask.from\_surface(self.ship\_img)` stvara collision mask za enemy ship na osnovu svoje slike. Collision mask je `Mask` objekat koji se koristi za otkrivanje sudara između dva objekta u igri.  `from\_surface` metod od `pygame.mask` modula kreira `Mask` objekat od datog  image `Surface`.

# <a name="enemy"></a>**Enemy**
### <a name="class-enemy"></a>**class Enemy**
Enemy ship klasa koja nasleđuje iz klase Ship

`		`Linija koda `self.mask = pygame.mask.from\_surface(self.ship\_img)` stvara collision mask za enemy ship na osnovu svoje slike. Collision mask je `Mask` objekat koji se koristi za otkrivanje sudara između dva objekta u igri.  `from\_surface` metod od `pygame.mask` modula kreira `Mask` objekat od datog  image `Surface`.

# <a name="collisions"></a>**Collisions**
Funkcija Collisions

Funkcija za detekciju collisions Pošto su enemy i player objekti, mi prosleđujemo: `collide(enemy, player)`, sto znaci, da je prvi objekat enemy ship, drugi objekat `player` ship

# <a name="collide-function"></a>**Collide function**
### <a name="funkcija-za-detekciju-collisions"></a>**Funkcija za detekciju collisions**
[permalink](https://github.com/Linuxiness/X-Galactic-Blitz/blob/1b124be56e7bf5720539eeb79b8247764bb82349/main.py#L207C1-L210)

\```

def collide(obj1, obj2):
offset\_x = obj2.x - obj1.x
offset\_y = obj2.y - obj1.y
return obj1.mask.overlap(obj2.mask, (offset\_x, offset\_y)) != None

\```

Znači, pošto su `enemy` i `player` objekti, mi prosleđujemo: `collide(enemy, player)`, sto znaci, da je prvi objekat `enemy ship`, drugi objekat `player ship` (ti naravno, gubis lives, ako enemy predje liniju ispod ekrana).

Izračunaj `offset` između pozicija dva objekta u x i y pravcima. `Offset` je razlika između x i y koordinata od obj2 i obj1. Pozovi `overlap` metod od `collision mask` od obj1 sa `collision mask` od obj2 kao svoj argument. `overlap` metoda vraća `pygame.Rect` objekat koji predstavlja oblast preklapanja dve maske, ili `None` ako se maske ne preklapaju. Ako povratna vrednost nije `None`, to znači da su se dva objekta sudarila, pa funkcija vraća `True`. U suprotnom, vraća se `False`.

# <a name="background-music"></a>**Background music**
Funkcije za upravljanje muzikom u pozadini

Učitajte i pokrenite muziku u pozadini background\_music()

Zaustavite muziku u pozadini


\------------------------------

\# uklanjanje karaktera s labela
\### funkcija da skloni karakter sa label-a


funkcija da skloni karakter sa label-a
input parametara je: keymap[event.key], enemies
keymap[event.key] - vrednost iz dictionary za taj key - dobija samo value ! enemies - enemies lista (koju on menja direktno.. jer je po referenci.. )

\------------------------------

\# main()
\### glavni dio funkcionalnosti

\- Glavni dio funkcionalnosti, koji pokreće aplikaciju i sve njene funkcije (main loop... )



\### provera, da li imamo dovoljno zivota, da nastavimo igrati.

objasnjenje u `main() `za code snippet: 

\# provera, da li imamo dovoljno zivota, da nastavimo igrati. ``` if lives <= 0: lost = True
stop\_music() scrolling = 0 lost\_count += 1 if lost: if lost\_count > FPS\*3: run = False else: continue ```



\------------------------------

\# main(), code snippet, check lives func.
\#### provera, da li imamo dovoljno zivota, da nastavimo igrati.
Proverite da li je broj preostalih života manji ili jednak 0. Ako jeste, podesi `lost` varijablu na True, što ukazuje da je igra izgubljena. Takođe, povećaj  `lost\_count` varijablu za 1.



\- Ako je igra izgubljena jer nema vise zivota, onda u sledeci if case (odmah posle ovog, ne ceka sledeci loop), on ce da proveri da li je lost varijable True. ako jeste, onda, ce da proveri, da li je igra izgubljena duze od 3 sekundi (znaci, lost\_count ce da se povecava, dok ne dodje do 3 sekundi.. ). i onda run varijabla ce se stavit na False. sto ce halt-ovati main loop (zato sto u sami while loop stoji: while run: , sto znaci, da while petlja izvrsava, dokle god, je run True.. sto u ovaj slucaj, pri sledecoj iteraciji za while petlju, nece biti True, i igra ce se zaustaviti)


\- I takodje, ako smo izgubili, varijabla lost ce biti na True, i time ce se zaustaviti sve sto se kretalo, i nece moci da se krece nista vise.<br>
`       `- I ovaj dio, ce da se execute i prikaze, kada se igra izgubi ! i time zavrsavajuci igru.. to je to.. 
#
# <a name="if-we-lose"></a>**IF WE LOSE**
\```

if lost: lost\_label = main\_font.render(“YOU LOST!”, 1, (255,255,255)) # da kreira label WIN.blit(lost\_label, ((WIDTH-lost\_label.get\_width())//2, (HEIGHT-lost\_label.get\_height())//2)) # i da ga prikaze na ekranu

\```

# <a name="main_menu"></a>**Main\_menu**
### <a name="launch-screen"></a>**launch screen**
Prva funkcija koja se pokreće, spawnuje main() (main loop programa), restartuje main loop kada se završi igra

# <a name="redraw_window-funkcija"></a>**redraw\_window funkcija**
Funkcija redraw\_window uzima četiri parametra: WIN, BG, scroll, and tiles.

## <a name="scrollable-background"></a>**Scrollable background**
`WIN` je Pygame prozorski objekat koji se koristi za prikaz elemenata igre kao što su tekst i slike.

`BG` je slika koja predstavlja pozadinu igre. 

`scroll` je celobrojna vrednost koja određuje koliko pozadina treba da se pomera vertikalno, i tiles je celobrojna vrednost koja određuje broj pločica (kopija) pozadinske slike koja treba da se prikaže.

Funkcija koristi petlju za crtanje više kopija pozadinske slike, vertikalno za vrednost `scroll` varijable. Petlja se nastavlja sve dok se ne nacrta (draw) određeni (specified) broj `tiles`.  

Nakon crtanja pozadine, funkcija crta tekstualne oznake za trenutni nivo igrača i broj života. Oznake se kreiraju korišćenjem Pygame font objekta pod nazivom  `main\_font`, i prikazuju se pomoću `WIN.blit()`.

Zatim, funkcija crta sve neprijatelje na listi pod nazivom `enemies` korišćenjem for petlje. Svaki neprijatelj je nacrtan (drawn) pomoću  `enemy.draw() metode.

Player se zatim crta pomoću `player.draw()` metodom.

Ako je igrač izgubio igru ( boolean vrednost pod nazivom `lost` je True), “YOU LOST!” label je napravljen  i prikazan u centru ekrana.

Konačno, funkcija ažurira ekran koristeći `pygame.display.update()`, i vraća ažuriranu `scroll` vrednost.  `scroll` vrednost koristi se za praćenje koliko pozadina treba da se pomera na sledećem frejmu (frame)  igre.

# <a name="words-file"></a>**words file**
./words.py je za svu listu riječi koje on meša (shuffle).

