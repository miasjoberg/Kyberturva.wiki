# Verkkoyhteyksien testaaminen

Verkkoyhteyksien toimivuutta voidaan testata käyttöjärjestelmän peruskomentojen avulla. Suurin osa toiminnoista pitää suorittaa järjestelmävalvojan oikeuksin.

## Verkkoasetukset
* Käytössä oleva varkkoasetukset saadaa komennolla  `ipconfig /all`
* DHCP-palvelimelta saadut verkkoasetukset nollataan komennolla `ipconfig /release`
* Uudet asetukset pyydetään komennolla `ipconfig /renew`

> :bulb: Parametri, jonka eteen tulee kauttaviiva (`/`) on nimeltään valitsin  (swicht). Windows - ja DOS-komennot käyttävät valitsimia . Osa verkkoakomennoista periytyy UNIX-käyttöjärjestelmästä ja siksi osassa komentoja käytetään tavuviivaa parametrien edessä. Esim arp -a. Komennot voivat olla myäös useammasta osato koostuvia, esim `route print`

## Yhteyden muodostuminen
Yhteyden muodostuminen edellyttää nimenselvityksen ja reitityksen  oikeaa toimintaa. Testaamiseen käytetään **PING** ( Packet iNternet Gropher).

Esim. komento `ping www.raseko.fi` selvittää , vastaako Rasekon web-palvelin.

```
C:\Users\mia.sjoberg>ping ict-opinnot.starasoft.intra

Pinging stara-sps19.starasoft.intra [10.66.0.21] with 32 bytes of data:
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127
Reply from 10.66.0.21: bytes=32 time<1ms TTL=127

Ping statistics for 10.66.0.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
DNS-palvelu toimii, koska ping kertoo palvelimen IP-osoitteen `10.66.0.21`. Myös yhteys on kunnossa koska kaikki neljä lähetettyä testipakettia tulivat takaisin lähettäjälle. 

> :warning: PING-komento käyttää **ICMP**- protokollaa ( Internet Control Message Protocol ), jossa ei ole porttinumeroita. Tästä syystä NAT-palvelua  käytettäessä vastauksia ei välttämättä saada, koska NAT-palvelin ohjaa vastaukset väärälle koneelle.

## DNS-vikojen selvittäminen 
Komennolla `nslookup` saa yhteyden omissa asetuksissa määriteltyyn nimipalvelimeen. Seuraavassa esimerkissä kysyytään Rasekon web-palvelimien tietoja:

```
C:\Users\mia.sjoberg>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> www.raseko.fi
Server:  DC1.starasoft.intra
Address:  10.66.0.2

Non-authoritative answer:
Name:    fi-rantala.seravo.com
Addresses:  2a01:4f9:3a:14d9::2
          2a01:4f9:4b:2349::2
          135.181.140.230
          135.181.132.118
Aliases:  www.raseko.fi
```
Vastaus saatiin oman nimipalvelimen välimuistista ( non-authoritative answer). Vastauksista selviää, että palvelimen todellinen nimi on `fi.rantala.seravo.com` ja että sillä on 2 IPv6-osoitetta ja 2 IPv4 osoitetta.

##  Reititysongelmien selvittäminen
Jos nimenselvityksessä ei ole ongelmia. lähdetään selvittämään , miksi yhteyttä ei voi muodostaa. Yleensä aloitetaan selvittämällä , kuinka pitkälle reititys toimii: onko vika omassa verkossa via operaattorin  verkossa tai kenties syvemmällä internetissä. Selvitys tehdään `tracert`- komennolla:

```

C:\Users\mia.sjoberg>tracert www.raseko.fi

Tracing route to fi-rantala.seravo.com [135.181.140.230]
over a maximum of 30 hops:

  1    <1 ms    <1 ms    <1 ms  192.168.231.1
  2    <1 ms    <1 ms    <1 ms  192.168.66.1
  3     1 ms     1 ms     1 ms  62-183-143-129.co.dnainternet.fi [62.183.143.129]
  4     1 ms     1 ms     1 ms  rai1-sr21.net.dnaip.fi [62.78.100.209]
  5     4 ms     4 ms     4 ms  dna.ficix1.ficix.fi [193.110.226.20]
  6     5 ms     4 ms     4 ms  hetzner.ficix1.ficix.fi [193.110.226.44]
```
Taulukosta nähdään, että liikenne menee omalta reitittimeltä eli oletusyhdyskäytävältä  (`192.168.231.1`) toiselle intranet-osoitteella varustetulle reitittimelle `192.168.66.1` ja sieltä operaattorin  (DNA) reitittimelle. Reitittimet, joiden nimessä on `ficix.fi` ovat eri operaattoreiden verkkoja yhdistäviä reitittimiä. FICIX on lyhenne sanoista **Finish Comercial Internet eXchange**

Jos reitinselvitys katkeaa heti alkuunsa, vika on lähimmässä reitittimessä tai konen IP-asetuksissa. Omat asetukset tarkistetaan `ipconfig` - komennolla. Jos reitittimen IP-osoite  (default gateway) on oikein , selvitetään onko se käynnissä ja varkossa. Sen voi tehdä esim. PING-komennolla. Jos kaapeli on irti tai reititin ei ole päällä sen MAC-osoitetta ei löydy silloin  ARP-välimuistista. Asian voi tarkistaa `arp -a`komennolla.

```
Interface: 192.168.231.113 --- 0x4
  Internet Address      Physical Address      Type
  192.168.231.1         c8-cb-b8-de-6b-00     dynamic
  192.168.231.100       9c-7b-ef-43-c9-13     dynamic
  192.168.231.102       84-a9-3e-8c-24-89     dynamic
  192.168.231.103       84-a9-3e-8c-24-c1     dynamic
  192.168.231.104       84-a9-3e-8c-24-92     dynamic
  192.168.231.106       84-a9-3e-8c-21-16     dynamic
  192.168.231.107       84-a9-3e-8c-24-40     dynamic
  192.168.231.108       84-a9-3e-8c-24-26     dynamic
  192.168.231.110       84-a9-3e-8c-24-70     dynamic
  192.168.231.114       84-a9-3e-8c-24-8c     dynamic
  192.168.231.116       84-a9-3e-8c-24-f5     dynamic
  192.168.231.117       84-a9-3e-8c-21-1a     dynamic
  192.168.231.119       84-a9-3e-8c-24-63     dynamic
  192.168.231.155       90-b1-1c-85-01-74     dynamic
  192.168.231.255       ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

```
Taulukosta nähdään että `192.168.231.1` on ilmoittanut MAC-osoitteekseen `c8-cb-b8-de-6b-00`, joten kaapeli on kiinni ja laitteen virrat ovat päällä.

Virhe voi olla reititystaulukossa . Sen sisältö selvitetään seuraavaksi `route print `- komennolla , joka antaa seuraavan vastauksen:

```
IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0    192.168.231.1  192.168.231.113     25

```
Reititystaulun ensimmäinen rivi kertoo, että kaikkien listaamattomien verkkojen liikenne ohjetaan reitittimen `192.168.231.1` kautta ja että verkkokortilla `192.168.231.113` on siihen suhteellisen nopea yhteys (Metric 25).

>:warning:  Tämä ns. kustannus (Metric) vaihtelee ei käyttöjärjestelmissä. Nykyisessä Windows:n reititystaulussa suuremmat numerot tarkoittavat parempaa nopeutta. Monissa muissa järjestelmissä pieni numero merkitsee nopeampaa yhteyttä ja 255 tarkoittaa saavuttomatonta verkkoa eli katkennutta yhteyttä. Uusimmissa Windows-versioissa kustannukset kuvaavat verkon nopeutta.

Seuraavaksi selvitetään, onko palomuurissa virheellinen sääntö joka estää yhteyden muodostamisen.


