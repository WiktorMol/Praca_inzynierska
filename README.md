# tytul/abstrakt (mod manager do gry league of legends)

# Wstep
- co jak dlaczego (lanie wody)
  - powod: dostarczenie qol, poniewaz jedyna dostepna opcja nie miala zadnego
    - od tamtego czasu pojawily sie inne opcje, co troche nieweluje ten powod w kontekscie roku 2026
- `stack choice` (wybor byl `o tak o`, wiec raczej tez lanie wody`
  - odniosnie importatow/nugetpackages nic raczej? jedyne co jest uzywane to: 
    - dwie paczki do kompresji plikow (zip, zstd, etc)
    - system.io.hashing (xxhash, fnva1) -- to eventualnie jest sens wspomniec
    - system.drawing.common (ui)
    - extended wpf toolkit (wpf byl wybrany `tak o` tez, wiec niby mozna by lac wode)
    - "cos do obrazow, webp, png, itd)
    - zaporzyczona od znajomego biblioteka do czytania plikow `bin`
	- `patcher` ktory umozliwia modom dzialanie ( jest tylko jeden) ( jakby )
# przeglad literatry
- literatura nie istnieje
- potencjalne zrodla do cytatow:
  - https://wiki.leaguetoolkit.dev/reference/file-formats/wad/
    - refrencje struktury plikow uczywanych w lidze legend
  - wiadomosci z discorda (czyli nie zrodlo)
  - wymuszone cytaty do ksiazek o designie / kompresji
  
# basics
- sposob w jaki aplikacja wczytuje mody do pamieci/przechowuje i na nich operuje
  - w tym w jaki sposob dziala `vfs like` uklad UI (mody/foldery sa trzymane jako lista objektow, gdzie kazdy posiada 'parent folder id`, `path`(glownie do ustalenia glebokosci)
  - petla zbierania modow do wczytania w sposob uwzgledniajacy zarowno hierarchie folderow jak i wartosc `priority` na kazdym elemencie
- ?? front end implementacja -> dzialania zaznaczania i przenoszenia (nie jestem pewien czy to tez zawierac)
- ?? oglnikowy opis dzialania patchera

# Mod fixer (prawdopodnie mozna by sie w pracy skupic bardzej na tym, jako ze ogol aplikacji to prosty wrapper w miare, natomiast fixer posiada bardzej skomplikowana logike)
- opisanie problemu (1 akapit? )
- wybrane zalozeniem + wady i benefity tego wyboru -> `rekreacja` tego jak powinien mod wygladac i wziecie tego jako naprawiony mod  (1-2 akapity? )
  - wady:
    - do niektorych czesci wymaga plikow gry jako referencji
	- kadzy rodzaj moda (postac, mapa, itd) wymaga osobnego przystosowania (tylko postaci zostaly przystosowane)
	- raczne zakodowanie wzsytkiego co jest hardcodowane (edge cases)
  - benefity:
    - mozliwosc zestawienia z gra pozwala na wylapanie wiekszosci bledow (porownuje sciezki plikow, nie struktury vfx itd)
	- wszystkie pliki zalczone w modzie ktore nie sa uzywane sa usuwane, redukujac wielkosc moda (ale w przypadkach gdzie gra cos ma hardcodowane i kod nie uwzglednia tego, moze to zostac odjete)
- krotko o plikach bin, czyli skrutkura objektow w plikach gry
  - used hashes (malo tresci, ale wzglednie wazne)
    - "hash master" service
  - archiwa `wad`
    - logika ekstrakcji plikow z nich
  - w najprostszym uproszczeniu jest to list zestawow 3 wartosci, `field: type = value`, np `postac: postac = { [...] }`, `srednica: int = 5`
- rozwiazanie
  - parametry wstepne
    - postac
	- skin id
	- old patch
	- + preferencje (wspomnienie, bez wiekszego opisu)
	- determinacja podstawowych wartosci (brak podstatowych wartosci jest irytujacy dla uzytkownika, wiec poprawne rozpoznanie jest bardzo wazne)
  - pierwsza petla -> zebranie i procesowanie plikow bin (medium)
  - druga petla -> zebranie wszystkich wszystkich plikow (complex) 
  - zapisywanie / jakies podsumowanie

# ??? moze cos jeszcze potrzeba, ale nie wiem co
# conclusions ( nie za abrdzo wiem co tutaj zawrzec)



# ToC, bibliografia



mozliwe do zawarcia
- format `modpkg`, wzglednie nowy, biblioteka tego pliku w aplikacji byla napisana przez AI
- app auto-updating system (dziala w troche glupi sposob)
- inne elementy UI, aczkolwiek nie ma tam nic szczegolnie interesujacego

problemy:
- doslownie jedyne zrodlo ktore mozna sensownie cytowac, i tez raczej w sekcji o plikach bin/wad

---------
MD formatting: https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
