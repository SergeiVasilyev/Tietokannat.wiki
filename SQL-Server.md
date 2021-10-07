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

## SQL server configuratio manager 
Oletuksena SQL server Express käyttää asetuksia, jotka on tarkoitettu paikalliselle tietokannalle. Jotta kolmannen osapuolen sovelukset voivat käyttää palvelimen tietokantoja, on otettava käyttöön `TCP/IP` ja asettava palvelin kuunteleman porttia 1433.

![SSCM Pääikkuna](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/sql%20server%20config.png)

1. SQL server service:n uudelleen käynnistys 
2. Palvelimen käyttämät protokollat
3. Asiakasohjelmistojen protokollat
Aktivoidaan kaikki protokollat sekä palvelin- että asiakassovelluksiin

![TCP/IP asetukset](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/SSCM%20tcp.png)

Dynamisen portin asetus poistetaan tyhjentämällä Dynamic Ports -kenttä ja kirjoittamalla `1433` TCP Port -kenttään. Asetusmuutoksen jälkeen SQL Server Service on käynnistettävä uudelleen.

## Palomuuri
SQL Serever instanssi tarvitsee liikenteen sallimisen sen käyttämään TCP-porttiin. Jokaisella instanssilla on oma portti. Ensimäinen instassin portinumero on `1433` Windows Defender palomuuriin luotiin sääntö `SQL Server default instance`

```
Name                  : {B6505678-EB4E-4302-A705-B8DDB3A72DB1}
DisplayName           : SQL Server default instance
Description           : Salli yhteydet Microsoft SQL Server oletusporttiin TCP-protokollalla
DisplayGroup          : 
Group                 : 
Enabled               : True
Profile               : Private
Platform              : {}
Direction             : Inbound
Action                : Allow
EdgeTraversalPolicy   : Block
LooseSourceMapping    : False
LocalOnlyMapping      : False
Owner                 : 
PrimaryStatus         : OK
Status                : The rule was parsed successfully from the store. (65536)
EnforcementStatus     : NotApplicable
PolicyStoreSource     : PersistentStore
PolicyStoreSourceType : Local
```

# SQL Menegment studio SSMS
Graafinen hallintatyökalu asennettiin seuraavan hakemistoon: `C:\Program Files (x86)\Microsoft SQL Server Management Studio 18`

## Asetusmuutokset 
Sovelluskehitystä varten sallitaan tietokannan rakenteiden muuttaminen siten, että dataa sisältävä taulu voidaan tuhota. Asetus löytyy `Tools` - valikosta valinnasta `Options`.

![SQL Server Management studio Designer options](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/Ssms_ZSi2yEYlbU.png)

Poistetaan valinta kohdasta `Prevent saving changes that require table re-creation`

# DBeaver 
Testidatan syöttämineseen käytetään DBeaver-sovellusta. Se on tarkoitettu monitoimittajaympäristöön ja käyttää `JDBC` - ajureita. Yhteiden muodotuksen yhteydessä se lataa ajurin, jos sitä ei ole aiemmin tietokoneeseen. Setukset ilmenevät seuraavasta kuvasta

![DBeaver config](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/DBeaver%20connection%20configuration2.png)

1. Palvelimen IP-osoite tai nimi: paikallisessa koneessa joko `127.0.0.1` tai `localhost`
2. Palvelimen TCP-portti `1433`
3. Tietokannan nimi `Vuokraus`
4. Käyttäjän tunnistamistapa `Windows authentification`
5. Näytetään kaikki nimivaruudet (schema)

Asetusten tekemisen jälkeen muistettava yhteyden toiminnan testaaminen `Test Connection` -painikkeella.










