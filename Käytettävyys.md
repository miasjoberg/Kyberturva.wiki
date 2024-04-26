# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testata käyttöjärjestelmän peruskomentojen avulla. Suurin osa toiminnoista pitää suorittaa järjestelmävalvojan oikeuksin.

## Verkkoasetukset
* Käytössä oleva varkkoasetukset saadaa komennolla  `ipconfig /all`
* DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`
* Uudet asetukset pyydetään komennolla `ipconfig /renew`

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin  (swicht). Windows - ja DOS-komennot käyttävät valitsimia . Osa verkkoakomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrien edessä. Esim arp -a. Komennot voivat olla myäös useammasta osato koostuvia, esim route print