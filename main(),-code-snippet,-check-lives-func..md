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





- provera, da li imamo dovoljno zivota, da nastavimo igrati.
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








