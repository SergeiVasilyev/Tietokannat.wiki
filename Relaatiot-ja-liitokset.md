# Relaatiot 
SQL-pohjaisissa tietokannoissa taulut liitetään toisiinsa relaatioiden avulla. Tämän tarkoituksena on varmistaa tietokannan tietojen järkevyys. Tästä käytetään nimitystä eheys (integrity). Tarkkaan ottaen taulujen yhteydessä puhutaan viite-eheydestä (referential integrity). Relaatiot syntyvät ns. normalisoinnin tuloksena (normalization).

## Yksi-yhteen
Yksi-yhteen relaatio on sallittu, mutta tekee tietokannasta monimutkaisemman kuin olisi tarpeen. Seuraavassa kuvassa yksi-yhteen relaatio.

![Yksi-yhteen relaatio](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/1_Yksi-yhteen-liitos.png)

Relaatio poistetaan ja sijoitetaan viiteavain taulun sarakkeet perusavaintauluun

![purettu yks-yhteen](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/2_purettu_yks-yhteen.png)

## Yksi-moneen
Tämä on relaatio, jota tavoitellaan. Esim. asiakkaalla on monta yhteyshenkilöä. Yhteyshenkilöiden tiedot sijoitetaan omaan tauluun ja rivit kytketään asiakkaaseen viiteavainen (foreign key) avulla.








