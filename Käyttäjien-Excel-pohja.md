# Excel-taulukko jolla voidaan lisätä käyttäjiä AD:hen järkevässä muodossa.

## Taulukkoon valitut kentät

| Kenttä | Sisältö |
| ------ | ------- |
| GivenName | Etunimi | 
| Surname | Sukunimi |
| Name | Koko nimi |
| SamAccountName | käyttäjätununnus |
| UserPrincipalName | Domain-nimi |
| DisplayName | Näyttönimi |

``` Name ``` muodostetaan kenttien ``` GivenName ``` ja ``` Surname ```perusteella, kaavalla ```=A2 & " " & A6 ```, joka luo sisällöksi GivenName Surname.



