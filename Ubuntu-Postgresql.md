Latasin repositoryn ja ubuntun, tee se näin:

`sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list`
`wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
`sudo apt-get update`
`sudo apt-get -y install postgresql-15`

***
Latasin postgresql oletus asetuksilla ubuntu repositorystä, apt-get komennolla.

Sitten piti configuroida muutama asetus eri tavalla paikoista: `/etc/postgresql/14/main/postgresql.conf`  sekä  `/etc/postgresql/14/main/pg_hba.conf`

### **1. Ensin mennään cd komennolla oikeaan paikkaan. esim:**

`cd /etc`

`cd postgresql`

`cd 14`

`cd main`

`sudo nano postgresql.conf`

 siellä connection settings kohta "#listen_addresses = "local host"" muutetaan: listen_addresses = '*' (risuaita alusta pois sekä viimeneinen osa muutetaan tähteen.)
 
sekä connection settings kohta "#superuser_reserved_connections = 3" muutetaan: superuser_reserved_connections = 3 (risuaita pois)

### **2. Jos olet viellä main hakemiston alla, tee seuraava:**

`sudo nano pg_hba_conf`

 kun liikut näkymää vähän alaspäin vastaan tulee sinisen tekstin jälkeen pätkiä valkoista tekstiä. Sinne lisää Ipv6 tekstirivien alapuolelle alla oleva tekstin pätkä.

Allow connections from local network

host     all             all             192.168.192.0/24        scram-sha-256

### **3. Sitten palomuurin kimppuun**

 lataa app storesta "firewall configuration", kun olet ladannut sen, avaa sovellus.
 Paina etusivulta kohdasta "status" palomuuri päälle, sitten paina rules ja rulesin ala reunasta "+" merkkiä eli "ADD RULE"
 Siellä menemme simple lehdelle jossa määritämme nimeksi nimen jonka haluamme, protocol kohtaan "TCP" ja porttiin portti joka luki postgresql nanossa ensimmäisessä vaiheessaa. (vakio 5432)
sitten paina portin perässä olevaa nuolta, se siirtää sinut advanced puolelle jossa painat vain kerran **add** nappia
Jos ei toimi tee `sudo ufw allow from 192.168.192.0/24 to any port 5432/TCP`

Voisimme sallia samalla webminin käytön palomuurista. Komennolla `sudo ufw allow from 192.168.192.0/24 to any port 10000`

### **4. Postgres käyttäjän luonti.**

Postgressiin pitää tehdä pää käyttäjä, teemme sen näin:

`sudo -i -u postgresql`

sitten lisää tietokoneesi salasana, jonka jälkeen tee:

`psql`

`CREATE ROLE käyttäjänimi PASSWORD salasana SUPERUSER INHERIT LOGIN` ======= (Salasana = Q2werty ||| Käyttäjä postgres) 

`/du` komennolla näet käyttäjän nimen kun olet psql paikassa.

### **5. Sitten yhdistetään toiseen koneeseen.**

Mene workstationiin missä on postgresql (ei tämä ubuntu).

Avaa PGadmin 4, Paina servers päällä mouse2 ---> Register ---> Server

General kohdassa kirjoita vain yhteyden nimi. 

**Connection** välilehteen:

**Hostname/address**, ubuntun ip osoite. (jos ei toimi määritä ubuntussa kiinteä ip, ei dhcp)

**Port**, portti joka on määritelty postgresql.conf tiedostossa sekä palomuurissa.

**Username**, käyttäjänimi minkä teit aikasemmin ubuntussa

**Password**, Salasana jonka teit aikasemmin ubuntussa

### **6. Webmin hallinta**

Ensin latasimme webminin-hallintasovelluksen ubuntuun käyttäjien ja palveluiden hallintaan, tältä sivulta ohjeet: **https://www.digitalocean.com/community/tutorials/how-to-install-webmin-on-ubuntu-20-04** Sovellus kuuntelee TCP porttia `10000`

### **7. paikkatietolaajennuksen postgis aasennus**

Tee `apt-update`, sitten:
`sudo apt install postgis`

Nyt se on asennettu
