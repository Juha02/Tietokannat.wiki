# SQL Server Express

Tietokannan asennustiedot löytyvät [Microsoftin viralliselta lataussivulta](https://www.microsoft.com/en-us/Download/confirmation.aspx?id=101064)

## Keskeiset asetukset 

| Asetus | Arvo |
|---|---|
Asennushakemisto | `C:\Program Files\Microsoft SQL Server\`
Instanssinimi | `SQLExpress`
Instanssi-ID | `SQLEXPRESS`
Aakkostus | `Finnish_Swedish_CI_AS`
SA-salasana | Q2werty
Datahakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data`
Lokihakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Data`
Varmistushakemisto | `C:\Program Files\Microsoft SQL Server\MSSQL15.SQLEXPRESS\MSSQL\Backup`

Tietokannan hallintajärjestelmälle annettiin oikeudet levyhuoltoon ja R-kieli poistettiin käytöstä. `Filestream` otettiin käyttöön ja sallittiin siihen liittyvät etäyhteydet. Muutoin käytettiin oletusasetuksia.

## SQL Server Configuration Manager
Oletuksena SQL Server Express käyttää asetuksia, jotka on tarkoitettu paikalliselle tietokannalle. Jotta kolmannen osapuolen sovellukset voivat käyttää palvelimen tietokantoja, on otettava käyttöön `TCP/IP` jaa asetettava palvelin kuuntelemaan porttia `1433`.


## Palomuuri
SQL Server instanssi tarvitsee liikenteen sallimisen sen käyttämään TCP- porttiin. Jokaisella instanssilla on oma portti. Ensimmäisen instanssin porttinumero on `1433` Windows Defender palomuuriin luotiin sääntö `SQL Server default instance`

# SQL Server Management Studio SSMS
Graafinen hallintatyökalu asennettiin seuraavaan hakemistoon : `C:\Program Files (x86)\Microsoft SQL Server Management Studio 18`

## Asetusmuutokset
Sovelluskehitystä varten sallitaan tietokannan rakenteiden muuttaminen siten, että dataa sisältävä taulu voidaan tuhota. Asetus löytyy `Tools`-valikosta valinnasta `Options`.