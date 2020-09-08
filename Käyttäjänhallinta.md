Käyttäjien tärkeimmät asetukset voidaan dokumentoida PowerShell-scriptillä 'Users-script.ps1'.

```powershell

# Haetaan AD-käyttäjän olennaiset tiedot

# Kysytään käyttäjältä minkä nimiseen tiedostoon dokumentoidaan.
$Tiedosto = Read-Host "Anna tiedoston polku ja nimi"

#Luetaan AD-käyttäjät muuttujaan
$Kayttäjät = Get-ADUser -filter * -Properties AccountExpirationDate, Office, OfficePhone, Description, DisplayName, whenChanged, whenCreated

# Putkitetaan tiedot CSV-tiedostoon.

$Kayttäjät | Export-Csv -Encoding Unicode -Delimiter ";" -Path $Tiedosto

```

