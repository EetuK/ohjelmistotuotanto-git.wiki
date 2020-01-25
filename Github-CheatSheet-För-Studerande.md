# Github CheatSheet För Studerande

|  |  |
|--|--|
| ***Asetukset*** |  |
| ```git config --global user.name “[nimi]”``` | Asettaa käyttäjän nimen |
| ```git config --global user.email “[sähköposti]”``` | Asettaa käytettävän sähköpostin  |
| ***Asennus*** |  |
| ```git init``` | Alustaa gitin tämän hetkiseen kansioon |
| ```git clone [url]``` | Kloonaa git tietolähteen  |
| ***Työskentely*** |  |
| ```git status``` | Näyttää muokatut tiedostot kansiosta ja seuraavasta "commitista" |
| ```git add [tiedosto]``` | Lisää tiedoston seuraavaan "committiin" |
| ```git reset [tiedosto]``` | Palauttaa tiedoston lähtevästä "commitista" |
| ```git diff``` | Näyttää muutokset joita ei vielä olla "commitoimassa" |
| ```git diff --staged``` | Näyttää muutokset joita ollaan "commitoimassa" |
| ```git commit -m "[kuvaava viesti]"``` | Tallentaa "commitin" uutena tilana |
| ***Haarat*** |  |
| ```git branch``` | Listaa olemassa olevat haarat |
| ```git branch [haaran-nimi]``` | Luo uuden haaran |
| ```git chekout [haaran]``` | Vaihtaa toisen haaran käyttöön |
| ```git merge [haaran]``` | Yhdisää annetun haaran nykyiseen |
| ```git log``` | Listaa kaikki "commitit" tämänhetkisessä haarassa |
| ***Jakaminen*** |  |
| ```git remote add [alias] [url]``` | Lisää osoitteen git repositoryyn aliaksella |
| ```git fetch``` | Päivittää kaikki haarat ajantasalle ulkoisesta tietolähteestä |
| ```git pull``` | Päivittää tämänhetkisen haaran ajantasalle ulkoisesta tietolähteestä |
| ```git push [alias] [haara]``` | Lähettää paikallisen haaran muutokset ulkoiseen tietolähteeseen|