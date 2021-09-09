# Relaatiot
SQL-pohjaisissa tietokannoissa taulut liitetän toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokannan tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity). Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns. Normalisoinnin tuloksena (normalization).

## Yksi yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisi tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

![Yksi-yhteen-relaatio](https://github.com/Juha02/Tietokannat/blob/main/docs/Pics/N%C3%A4ytt%C3%B6kuva%202021-09-09%20095830.png)

> _Yhdellä asiakkaalla on yksi Y-tunnus_

Relaatio poistetaan ja sijoitetaan viiteavaintaulun sarakkeet perusavaintauluun.

![Purettu](https://github.com/Juha02/Tietokannat/blob/main/docs/Pics/korjattu%202021-09-09%20111318.png)

## Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esimerkiksi asiakkaalla on monta yhteyshenkilöä. Yhteyshenkilöiden tiedot sijoitetaan omaan tauluun ja rivit kytketään asiakkaaseen viiteavaimen (foreign key) avulla.

![Yksi-moneen-relaatio](https://github.com/Juha02/Tietokannat/blob/main/docs/Pics/yksi%20moneen%20litos%202021-09-09%20112158.png)

> Yhdellä asiakkaalla on monta yhteyshenkilöä

## Monta-moneen
Monta-moneen-relaatio on kielletty. Se puretaan kahdeksi yksi-moneen-relaatioksi uuden taulun eli ns. välittävän käsitteen avulla.

![Monta-moneen](https://github.com/Juha02/Tietokannat/blob/main/docs/Pics/Monta%20moneen%202021-09-09%20113517.png)



