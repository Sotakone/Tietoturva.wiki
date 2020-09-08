# Toimialueen ryhmäkäytäntö (Default Domain Policy)

Toimialuetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:
* Tili lukittuu kolmesta virheellisestä salasanasta.
* Lukituksen voi avata vain järjestelmänvalvoja.
* Virheellisten salasanojen laskuri nollataan 24 tunnissa.
* Pakotettu uloskirjaus sallittujen kirjautusmisaikojen ulkopuolella.

## Scripti ryhmäkäytäntöjen dokumentointiin
Ryhmäkäytännöt voi dokumentoida scriptin `GPO-raportti.ps1` avulla.

```powershell
#Kerätään tiedot GPO-reporttiin.

#Kysytään käyttäjältä mihin tiedostoon käyttäjät dokumentoidaan.
$Tiedosto = Read-Host "Anna tiedoston polku ja nimi"

#Luodaan kaikki GPO:t sisältävä HTML-raportti ja talletetaan se.
Get-GPOReport -All -ReportType Html -Path $Tiedosto
```

## Ryhmäkäytäntöraportti

[GPO-raportti](https://github.com/Sotakone/Tietoturva/blob/master/gpo-raportti.html)