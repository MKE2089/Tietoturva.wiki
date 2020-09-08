Käyttäjien tärkeimmät asetukset voidaan dokumentoida PowerShell-scriptillä ```'Users-script.ps1' ```.

```powershell

# Haetaan AD-käyttäjän olennaiset tiedot

# Kysytään käyttäjältä minkä nimiseen tiedostoon dokumentoidaan.
$Tiedosto = Read-Host "Anna tiedoston polku ja nimi"

#Luetaan AD-käyttäjät muuttujaan
$Kayttäjät = Get-ADUser -filter * -Properties AccountExpirationDate, Office, OfficePhone, Description, DisplayName, whenChanged, whenCreated

# Putkitetaan tiedot CSV-tiedostoon.

$Kayttäjät | Export-Csv -Encoding Unicode -Delimiter ";" -Path $Tiedosto

```

# Scripti ryhmäkäytäntöjen dokumentointiin

## Ryhmäkäytännön voi dokumentoida scriptin ``` 'GPOraportti.ps1' ``` avulla:

```powershell
# Scripti, joka tuottaa HTML-pohjaisen raportin ryhmäkäytännöistä

# Kysytään käyttäjältä tiedoston nimi ja polku

$Tiedosto = Read-Host -Prompt "Anna tiedoston polku ja nimi"

# Luodaan kaikki GPO:t sisältävä HTML-raportti ja tallennetaan se
Get-GPOReport -All -ReportType Html -Path $Tiedosto
```
Viimeisin [GPO-raportti](https://github.com/MKE2089/Tietoturva/blob/master/GPORaportti.html) löytyy code-sivulta 