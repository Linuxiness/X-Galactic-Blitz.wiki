# X-Galactic-Blitz

X-Galactic-Blitz: Defending Earth with SpaceX

------

# Hello fellow citizen
Welcome to ultimate... 
<br><br>

![](https://i.imgur.com/52HeJRU.gif)

[Enjoy your coding](https://www.youtube.com/watch?v=YZ5tOe7y9x4)

--------

# Ej !

Nemoj da me pitaš `koji deo posla ja treba da radim`.
<br>
Izaberi bilo šta, što misliš da znaš da uradiš iz Issues, i uradi.. 
"Assign" yourself, i radi na jedan Issue at the time. 
<br>Ako rešiš sve, super. Olakšao si svima, da dobiju bodove.
<br>
Jer ima dovoljno, kompleksnosti u tim Issues, da se moze kreirati jos dodatne funkcionalnosti, tako da samo ti počni da radiš na neki od Issues il ubaci neki novu funkcionalnost, koji si primetio da zelis da dodas

--------

## Info
Ovde (Wiki) stavljamo sve za dijagrame, dokumentaciju ... 

ovde moze i tabele (kreiraj ovde direktno u markdown (da bi bilo pregledno.. ) ) i sve fajlove koji se kreiraju u gaphor stavljati.. 
da bi bilo pregledno.. 

Wiki je reversible kao i github, u slučaju da nesto [zezneš mozes ispraviti i vratiti](https://stackoverflow.com/a/24797660/17848947) 




###### Note to (me) self:

> U `develop` branch ide, pre no u `main`.

> svaka grupica, u svoj branch .. 

---------
### Ko je u koju grupicu: 
```
group0 - igor lerinc 

group1 - 

group2 - 

group3 - 
```
<br>
Ove grupice su tu, ako neko od vas, po dvoje, zeli da radi, na taj jedan feature ako je teško. <br>
Premda (jedan) issue je sasvim obiman i dovoljan da jedna osoba to može sama rešiti, ali eto, ovde stoji, da ima sve za organizaciju ako zatreba.. 




-----------
# Quick start 

Vidi diskusije, počev [od pinned message-a](https://github.com/Linuxiness/X-Galactic-Blitz/discussions/17)

-----------

# Guidelines for project


Ovo su guidelines, kojeg se drzimo, da bi bilo consistent i čitljivo, pridržavaj se toga .. 


Samo ja (igor) merge-ujem u `main` kao finalni working kod (kada se neki feature do kraja doradi.. pa moze safely da se ubaci.. )

prvo proveri da li radi u vas branch kako treba ta funkcionalnost;
koristite vaš `develop-group#` u koji testirate sve funkcionalnosti da radi kako treba (u koji i VI rešite merge conflicts ako ima neki), i onda mozete poslati u `develop` branch, u slucaju da radi sve (ako sve radi, bice odma i approved.. samo da nema merge conflict koji ja moram da rešavam, kada VI treba to unapred da rešite.. u vaš `develop-group#` ...  )
ako radi, šalješ `develop` branch, za koji takođe need approval for pull request by me :) ( u `develop` branch, se jos jednom proveri, da sve funkcionalnosti (na kojima radiš) rade kako treba i ako rade, ubaci se u `main` ako je funkcionalnost dorađena do kraja, ako nije dorađena do kraja, ostaje u `develop` dok se ne doradi do kraja.. )



### Commit Related Changes
A commit should be a wrapper for related changes. For example, fixing two different bugs should produce two separate commits. Small commits make it easier for other developers to understand the changes and roll them back if something went wrong.
With tools like the staging area and the ability to stage only parts of a file, Git makes it easy to create very granular commits.
	
### Commit Often
Committing often keeps your commits small and, again, helps you commit only related changes. Moreover, it allows you to share your code more frequently with others. That way it‘s easier for everyone to integrate changes regularly and avoid having merge conflicts. Having large commits and sharing them infrequently, in contrast, makes it hard to solve conflicts.

### Don't Commit Half-Done Work
You should only commit code when a logical component is completed.
Split a feature‘s implementation into logical chunks that can be completed quickly so that you can commit often. If you‘re tempted to commit just because you need a clean working copy (to check out a branch, pull in changes, etc.) consider using Git‘s «Stash» feature instead.

### Test Your Code Before You Commit
Resist the temptation to commit something that you «think» is completed. Test it thoroughly to make sure it really is completed and has no side effects (as far as one can tell). While committing half-baked things in your local repository only requires you to forgive yourself, having your code tested is even more important when it comes to pushing/sharing your code with others.
<br>Ne moras zuriti sa testing, to moze na kraju xD, samo je bitno, da pre nego merge-ujes u `develop` branch, da je testing isto ubačeno (jer to se trazi od predmeta, da sve ima fulirano, a to što u svoj branch negde nisi odmah napisao tests, nije bitno, samo je bitno da ga ima na kraju kada sredis sve ) ...
Ali ne zaboravi sta si sve radio, da bi te stvari testing uradio...
<br>Koristimo GitHub Actions, da automatski testira kod. Znači, mora da bude zeleno ! i onda su svi tests uspeli ! <br>
U `tests/` folder stavljaj, i ako imaš problema sa Github Actions, obrati mi se (igor), ali naravno obrati paznju da na tvoj lokalni passuje tests (mozes videti log output od Github Action.. pa mozda i sam znaćeš da rešiš)


### Write Good Commit Messages
Begin your message with a short summary of your changes (up to 50 characters as a guideline). Separate it from
the following body by including a blank line. The body of your message should provide detailed answers to the following questions:
– What was the motivation for the change? – How does it differ from the previous
implementation?
Use the imperative, present tense («change», not «changed» or «changes») to be consistent with generated messages from commands like git merge.
Having your files backed up on a remote server is a nice side effect of having a version control system. But you should not use your VCS like it was a backup system. When doing version control, you should pay attention to committing semantically (see «related changes») - you shouldn‘t just cram in files.


### Use Branches
Branching is one of Git‘s most powerful features - and this is not by accident: quick and easy branching was a central requirement from day one. Branches are the perfect tool to help you avoid mixing up different lines of development. You should use branches extensively in your development workflows: for new features, bug fixes, ideas...

I kada merge-ujete, brisite branches koji vam ne trebaju.. kada se merge-uje. Pise tamo odma, kada se merge-uje u pull request... da se obrise taj branch.. naravno, nemoj obrisati, branch, na koji radis.. dio za tvoju grupicu.. 


## Formatting Rules

- Prvo slovo veliko, za summary message

- __Always leave the second line blank.__  znači počinješ od 3 linije da pišeš long description..

zato što: first line (which is the commit title (summary message)), and actual commit message is on the third line.
Evo [vidi](https://imgur.com/shMknul.png) i to izgleda [readable](https://imgur.com/Xzqo3ya.png)

- I koristi description as bullet points:
```
  commit ae878fc8b9761d099a4145617e4a48cbeb390623
  Author: [removed]
  Date:   Fri Jun 1 01:44:02 2012 +0000

    Refactor libvirt create calls

     - Minimize duplicated code for create

     - Make wait_for_destroy happen on shutdown instead of undefine

     - Allow for destruction of an instance while leaving the domain
```



## Issues
Ovo je jako vazno. 
U [issues](https://github.com/Linuxiness/X-Galactic-Blitz/issues), svaka grupica ima svoj broj za labels (labels za issues koristi) (grupica 1 je broj 1 , grupica 2 je broj 2, grupica 3 je broj 3 ),
i tu treba u okviru vaše grupice, da stavljate sve u vezi vašeg dijela posla. bugs, TODO, želje, features, itd.. 

Labels bez broja, vazi za cijeli program, van vašeg dijela posla, koji treba ili zajednički effort, ili neko drugi u okviru naše grupe, da odradi.. (tu mozes ubaciti feature improvements i slicno.. da to bude dokumentovano ... )

<br>
I takođe, bilo bi super, da stavis za taj Issue, "Assignees", _sebe_ ako ces da radis na taj Issue.
Zato sto tako pročišćavaš za sebe i druge, da samo ti ćeš raditi na tome, da drugi znaju, i zato što lako filtiraš issues, i znaš šta tačno kreiraš. 
I lakše kreiras sve dodatne Issues koje nastanu iz toga, koje ti sve dorađujes. 
I time, nećeš se zbuniti što ima toliko puno Issues, kada ga pravilo filtiraš.. 
<br><br>

- Jos jedan note u vezi Issues:
U `Closed`, svi koji imaju [closed this as not planned](https://github.com/Linuxiness/X-Galactic-Blitz/issues?q=is%3Aissue+is%3Aclosed+archived%3Afalse+reason%3A%22not+planned%22) , to znači, da je to nesto, sto je ideja, da se to moglo uraditi, ali se odustalo od toga i nije se implementiralo, zato sto nije prioritet i zato sto nije relevantno (zahteva mnogo vise koda, i custom solutions, koje mozda u pygame to nije optimalno raditi). Tako da imaj na umu, ako nema više nijedna ideja, kako bismo mogli poboljšati igru, ovakvi tipovi issues, su tu da do kraja doradimo igru na sve načine.

## Milestones
Takođe, ako oćeš, koristi [Milestones](https://github.com/Linuxiness/X-Galactic-Blitz/milestones), da lakse organizujes issues na kojima radis trenutno. 
I time je to kao tracker, kolko je odrađeno.. i kada i šta.. 
<br>
I time da znaš, koliko ti je još ostalo da odradiš, od svih tih Issues


## Discussions

I takodje, sva diskusija u okviru pod-grupica, ili cijele grupe, se obavlja isključivo kroz [Discussions](https://github.com/Linuxiness/X-Galactic-Blitz/discussions), kako bi sve moglo da se track-uje


## Docs

Docs (dokumentacija), moze biti korišćeno da dokumentuješ opis kako raditi sa tom funkcijom, koji su mu input parametri, kao i ako je neka kompleksnija funkcija, da opišeš detaljnije tu funkciju. Sve ostalo, dovoljno je komentari u kodu.. 


- Mozes staviti ovde (wiki [Dokumentacija](https://github.com/Linuxiness/X-Galactic-Blitz/wiki/Dokumentacija-koda-overview),
u njoj, stavi sve što već ima u source code, samo referencira sa [permanent link to a code snippet](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-a-permanent-link-to-a-code-snippet).
Takođe, ima i [ovde](https://docs.google.com/document/d/1pZIDQpLud07NYHRi7A4La0uZnn1pSfFZsgGgxT9DAbE/edit?usp=sharing) , jer podrzava linking.. 



- A u sami source code koristiš [docstring](https://realpython.com/documenting-python-code/#documenting-your-python-code-base-using-docstrings), da bi samo, tu imao, neki kratki docs.. <br>
Koji se poziva sa `help(func_name)` ili `print(func_name.__doc__)`  gde je `func_name` ime funkcije ispod koje si napisao doc string...




## Comments
[Best practices](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/)
<br>


---------------------------------

### Safety
Samo ja (igor), imam write permissions za `devel` i `main` branches, koji zahtevaju review od mene da bi se merge
I takodje, branches `develop-group1`, `develop-group2`, `develop-group3`, su isto zahteva review, od bilo koga (to je ta druga osoba u pod-grupici), samo da bi se sprečilo, accidental merge u glavni koji sluzi za podgrupicu za testiranje i rad na features 
<br>
Prvi merge-u, ovi `patch-#` koji se kreiraju, obavezno obrisite, da se ne clutter-uje :O , ostavite samo ono na čemu radite, i kada zavrsite sa branch nekim, (neki side feature ? ), i merge-ujete, zatvorite isto takodje.. 
<br>
Kada središ sve što treba i ubaciš u `develop-group#`, onda samo pull request, i biću obavešten. Ako nema konflikata i ako cijeli kod u cjelini radi sa svime ostalime, onda ću ga mergovati. I to je to.
<br>
Samo pazite da ne obrisete `develop-group1-3`, iako msm, da neće ni dozvoliti da se obriše.. 

---------

References: 
[Git](https://quickref.me/git)
