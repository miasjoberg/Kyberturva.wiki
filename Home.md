# VMWare-verkko ( NAT Network )

WMWaren Nat-verkossa on valmiina TCP/IP- verkon ydinpalvelut. Koulun koneissa on seuraavanlainen:
WMWares Nat networl contains TCP/IP core services. Classroom computers has following structure:


![WMWareNATVerkko drawio](https://github.com/miasjoberg/Kyberturva/assets/142009159/dde84042-fab1-43f0-a801-33c1dd1c35ab)


**VMWaren-virtuaalinen lähiverkko**

## DNS-palvelimet
DNS-palvelimen (Domain Name Service ) tehtävänä on kertoa mistä IP-osoitteesta palvelin löytyy. Esimerkiksi, jos käyttäjä kirjoittaa selaimen
osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksissa määriteltyyn  DNS-palvelimeen ja kysyy siltä,
mikä IP-osoite www.raseko.fi-koneella on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta,
se välittää kysymyksen eteenpäin seuraavalla DNS-palvelimelle . Oletuksena DNS-palvelimena on VMWareDNS-palvelin. Se välittää kysymyksen edelleen luokan DSN-palvelimelle, jos ne eivät osaa vastata, kysymys menee Rasekon Internet- operaattorin  DNS-palvelimelle.

## DNS Servers
The main purpose of the DNS Server is to tell what*s computer IP-address when an user knows its name. Eg if user enter **www.raseko.fi** to this browser 
address bar, his computer contacts a DNS server. The address of DNS server be found from computers network settings. If users own organinizational DNS server cant*t give the answer, the question will be forwarded to a next level DNS server. In our case the first DNS will be VMWares international DNS server. If it can*t resolve the IP, it will forward question to class rooms DSN servers. If those servers can*t find address it will be forwarded to Raseko*s Internet Provides DNS Server.

Kun rakennetaan Windows-toimialue ( domain), ensin asennetaan hakemistopalvelin  ( Active Director , jonka asennuksen
yhteydessä luodaan  toimialueeen  DNS-palvelin. Kaikissa toimialueen  liitettävissä tietokoneissa ensisijaisena DNS-palvelimena pitää olla
tämän palvelimen IP-osoite. Esimerkin tapauksessa `192.168.196.10`. Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forwader**-palvelimiksi luokan DNS-palvelimet `10.66.0.2 ja  10.66.0.3` . Forvander-palvelimeksi voi tarvittaessa  myös määritellä  VMWaren DNS-palvelimen  `192.168.196.2` koska siitä on forward-luokan määritys luokan palvelimiin.

When you create a Windows Domain, you*ll install Directory servers first. INstallion consist a Domain Controller an a Domain Name Server where Domain
information  like computer and user accounts  can be found. After installion you must add class rooms DNN Servers `10.66.0.2 ja  10.66.0.3` to conficuration  of AD integrated DNS Servers. You can also use VMWare DNS Server as a forwarder if you don*t know real forwarder addresses.

## DHCP- palvelin

VMWAren NAT-verkossa on DHCP ( Dynamic Host Configuration Protocol) Sen tehtävänä on antaa koneille niiden
tarvitsemat  IP-asetukset:
The Purpose of DNS Server in provide IP settings to computer in local area network ( LAN)

* IP-osoite ( IP Address )
* verkkopeite ( Net Mask )
* reitittimen  ( default gateway ) IP-osoite (Next hop routers If address)
* DNS-palvelimen  IP-osoite ( IP address of organisation*s DNS Server)

Valitettavasti VMWaren DHCP ei osaa antaa AD-palvelimen integroidun  DNS-palvelimen IP-osoitetta. Siksi toimialueeseen
liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia. Esimerkin  **CyberWS1**-koneen asetuksiksi määritellään:

* IP-osoite : `192.168.196.39` ( jokin käyttämätön osoite jonka viimeineinen numero on alle 128 )
* Verkkobittien määrä 24 number of network bits)
* Reitittimen osoite: `192.168.196.2` ( VMWare Gateway) 
* Ensisijainen DNS-palvelin: `192.168.196.10` ( AD-koneen IP-osoite )

## Reititin 
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne . VMWare Gateway `192.168.196.2` yhdistää virtuaalien verkon `192.168.196.0/24`
luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden  Internet-operaattorin verkkoon ja operaattorin muut reitittimet lopulta internettiin.

Routers operates between networks. VMWare Gateway `192.168.196.2` connects the virtual network to class room psysical network. Router in class rooms network connects to operator network and other routers ultimately to the internet.

:warning: VMWare doesn*t give AD intgrated DNS address, but its own DNS address. When using VMWare disable WMWares*s DHCP and buil you own DHCP. IN our case we will install it to 2nd ADcomputer. IN testing enviroments you can use manual IP settings an all computers as follows

## NAT-prosessi

Reitittimeen on integroitu NAT-palvelu ( NetWork Address Translation) , joka muuttaa VmWare-verkon käyttämät IP-osoitteet oikean koneen käyttämäksi IP-osoitteeksi.


NAT( NetWork Address Translation) process converts private IP addressed used VMWares internal network to addresses use in the physical network. tO be precise the NAT in VMWare is NAPT process (Network Address an Port Translation) or some time called simply PAT (Port Address Translation)  which translates virtual machines IP addresses to real computer (ie, VMWare Host) Ip address and varying the port number so that may VMWare quest can use the same  IP when connecting to the internet. 