# SQL Server Express
Tietokannan asennustiedostot löytyvät

[SQL Server express](https://www.microsoft.com/en-us/bing/bing-wallpaper?pc=w045&icid=mscom_marcom_dlc)

## Keskeiset asetukset

| Asetus | Arvo |
|--------|------|
| Asennuhakemisto | `C:\Program Files\Microsoft SQL Server\` |
| Instanssinimi | `SQLExpress` |
| Instanssi-ID | `SQLEXPRESS` |
| Aakkostus | `Finnish_Swedish_CI_AS` |
| Autentikaatio | Seka-autentikaatio (mixed-mode), pääkäyttäjä koneen Admin-tunnus |
| SA:n salasana | Q2werty |
| Datahakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data` |
| Lokihakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data` |
| Varmistushakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Backup` |

Tietokannan hallintajärjestelmälle annettiin oikeudet levynhuoltoon ja R-kieli poistettiin käytöstä. Filestream otettiin käyttöön ja sallittiin siihen liittvät etäyhteydet Muutoin köytettiin oletusasetuksia.

## Palomuuri
SQL Serever instanssi tarvitsee liikenteen sallimisen sen käyttämään TCP-porttiin. Jokaisella instanssilla on oma portti. Ensimäinen instassin portinumero on `1433` Windows Defender palomuuriin luotiin sääntö `SQL Server default instance`

# SQL Menegment studio SSMS
Graafinen hallintatyökalu asennettiin seuraavan hakemistoon: `C:\Program Files (x86)\Microsoft SQL Server Management Studio 18`

## Asetusmuutokset 
Sovelluskehitystä varten sallitaan tietokannan rakenteiden muuttaminen siten, että dataa sisältävä taulu voidaan tuhota. Asetus löytyy `Tools` - valikosta valinnasta `Options`.

![SQL Server Management studio Designer options](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/Ssms_ZSi2yEYlbU.png)

Poistetaan valinta kohdasta `Prevent saving changes that require table re-creation`




