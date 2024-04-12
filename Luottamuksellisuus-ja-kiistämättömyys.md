# Windows- järjestelmän luottamuksellisuus

Suuremmissa yritysjärjestelmissä luottamuksellisuutta  ylläpidetään määrittelemällä resurreihin käyttäoikeuksia. Käyttöoikeudet annetaan käyttäjätunnuksille, joita ylläpidetään hakemistopalvelimien ( directoru server) avulla. Tiedostoille ja hakemistoille määritellään käyttöoikeus, joka mahdolistaa tietojen lukemisen, muokkaamisen tai poistamisen. Windows-pohjaisissa laitteissa käyttöoikeuksia  määritellään kahdella eri tasolla:

1. Jakotason oikeudet (share level security) mahdollistavat tiedon (kansion) jakamisen verkon käyttäjille. Oikeus tasot ovat suuripiirteisiä: lukuoikeudet tai kaiki oikeudet. Annetaan yleensä kaikille käyttäjille (every one) tai kirjautuneille käyttäjille (authenticated user).
2. Tiedosto oikeudet (file level security) ovat käytettävissä NTFS- alustetuilla levyillä. Niiden avulla  laajat jakotason oikeudet kavennetaan tarkoituksen mukaiseksi.

Suurissa organisaatioissa ei ole tarkoituksen mukaista määritellä käyttöoikeuksia yksittäisille käyttäjille. Käyttöoikeudet määritellään saman tapaisista käyttäjistä koostuville ryhmille **AGLP**- mallin (Accounts to Global groups to local qroups then Permission) mukaisesti. Kun hakemistopalveluun luodaan uusi käyttäjä, hänet liitetään jäseneksi AD-palvelimessa määriteltyihin valmiisiin käyttäjäryhmiin työtehtävien perusteella. AD:n ryhmät lisätään konekohtaisiin paikallisiin ryhmiin, joille annetaan sitten tarvittavat käyttöoikeudet, kuten:

* execute (X) ohjelman suoritusoikeus
* read (R) tiedoston lukuoikeus
* Write (W) tallennusoikeus
* modify (M) muokkausoikeus
* delete (D) tiedoston poisto-oikeus

Lisäksi voidaan määritellä vielä tarkempia oikeuksia, kuten tiedostolistaus-oikeus, attribuuttien ja laajennettujen attribuuttien katseluoikeus. 

Oikeus voidaan myöntää tai kieltää . Oikeuksien kieltäminen menee aina myöntämisen edelle. Esim. jos Domain admins-ryhmillä on kaikki oikeudet jonnekkin kansioon ja samalla Domain Users -ryhmältä on kielletty lukuoikeus, se poistuu myös Domain Admin -ryhmän jäseniltä, koska he kuuluvat aina myös Domain  Users -ryhmään.
