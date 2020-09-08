Käyttäjien tärkeimmät asetukset voidaan dokumentoida powershell-scriptillä `käyttäjätTSVtiedostoon.ps1`


```powershell
# Haetaan AD-käyttäjän olennaiset tiedot

#Kysytään käyttäjältä mihin tiedostoon käyttäjät dokumentoidaan.
$Tiedosto = Read-Host "Anna tiedoston polku ja nimi"

#Luetaan AD-käyttäjätiedot muuttujaan.
$Käyttäjät = Get-ADUser -Filter * -Properties AccountExpirationDate, Office, Description, DisplayName, OfficePhone, WhenCreated, WhenChanged 

#Putkitetaan tiedot CSV-tiedostoon.
$Käyttäjät | Export-Csv -Delimiter "`t" -Encoding Unicode -Path $Tiedosto


Write-Warning "Kaikkien käyttäjien tiedot tallennettu tiedostoon $Tiedosto"
```