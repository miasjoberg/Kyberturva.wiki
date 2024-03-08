# VMWare-verkko

WMWaren Nat-verkossa on valmiina TCP/IP- verkon ydinpalvelut. Koulun koneissa on seuraavanlainen:


![WMWareNATVerkko drawio](https://github.com/miasjoberg/Kyberturva/assets/142009159/0bb06717-6e8d-48f4-9db4-a23fcc28a609)

## DNS-palvelimet
DNS-palvelimen tehtävänä on kertoa mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen
osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn  DNS-palvelimeen ja kysyy siltä,
mikä IP-osoite www.raseko.fi on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta,
se välittää kysymyksen eteenpäin seuraavalla DNS-palvelimelle . Oletuksena DNS-palvelimena on VMWareDNS-palvelin. Se välittää kysymyksen edelleen luokan DSN-palvelimelle, jos ne eivät osaa vastata, kysymys menee Rasekon Internet- operaattorin  DNS-palvelimelle.
