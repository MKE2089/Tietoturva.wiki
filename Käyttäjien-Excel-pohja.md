# Excel-taulukko jolla voidaan lisätä käyttäjiä AD:hen järkevässä muodossa.

## Taulukkoon valitut kentät

| Kenttä | Sisältö | Sarake |
| ------ | ------- | ------ |
| GivenName | Etunimi | A1 |
| Surname | Sukunimi | B1 |
| Name | Koko nimi | C1 |
| SamAccountName | Käyttäjätununnus | D1 |
| UserPrincipalName | Domain-nimi | E1 |
| DisplayName | Näyttönimi | F1 |

Koko nimi muodostetaan kenttien ``` GivenName ``` ja ``` Surname ```perusteella, kaavalla ```=A2 & " " & A6 ```, joka luo sisällöksi GivenName Surname.



