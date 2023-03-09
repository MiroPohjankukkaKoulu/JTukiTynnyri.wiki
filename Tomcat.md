# TomCat asennuksia
---
## Java-pohjaiset web-plavelut
Apache on luonut java sovelluksia tukevan Tomcat web.palvelimen. sen suosio on vähentynyt viimeaikoina, kun uset organisaatiot ovat siirtyneet Docker-sovelluksiin.

Alkuperäinen ohje löytyy: https://itslinuxfoss.com/how-to-install-tomcat-nine-on-debian-eleven/

##Asennus ohje:
Ensin java asennetaan `sudo apt install default-jdk`

Sitten tomcat9 `sudo apt install tomcat9 -y`

Sittenluodaan tomcat9 niminen ryhmä `sudo groupadd tomcat9`, Sitten käyttäjä ryhmään `sudo useradd -s /bin/false -g tomcat9 -d /etc/tomcat9 Q2werty`

Sitten käynnistä tomcat `sudo systemctl start tomcat9`, Voit tarkistaa menikö päälle `sudo systemctl status tomcat9`

Sitten muokkaamme xml tiedostoa nanon kanssa `sudo nano /etc/tomcat9/tomcat-users.xml`, sinne lisäämme loppuun, rivin "/tomcat-users" yläpuolelle tekstin
```
<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="itsfoss" password="mypassword" roles="admin,admin-gui,manager,manager-gui"/>
```
**Password kohtaan Q2werty ja username kohtaan mpadm**


Sitten käynnistetään sovellusuudelleen `sudo systemctl restart tomcat9`

Sitten avataan tomcat9 `http://localhost:8080/`

Asennetaan admin työkalut `sudo apt install tomcat9-admin`

Niihin pääsee käsiksi menemällä `http://localhost:8080/manager/html`

Tai voit myös mennä `http://localhost:8080/host-manager/html`


jos ei toimi `sudo ufw allow 8080`
---

## Geoserver
paikkatietojen jakamiseen ja karttojen katseluun käytetään usein GeoServer-palvelinta. Sen voi asentaa suoraan tai lisätä sen tomcat sovelluksena. Seuraavassa esimerkissä on asennusohje Tomcat-9-palvelimeen. Sen voi ladata wat tiedostona osoitteesta `https://geoserver.org/release/maintain/` ja purkaa tomcat-palvelimen `/var/lib/tomcat/webapps`- hakemistoon. Tiedosto tulee zippinä, koska sitä käytetään myös Windows-pohjaisissa Tomcat-palvelimissa. Debianissa ei ole vakiona unzip-sovellusta, vaan se on ensin asennettava komennolla sudo apt install unzip. Purkaminen pitää suorittaa pääkäyttöoikuksin: `sudo unzip geoserver-2.21.4-war.zip *.war -d /var/lib/tomcat9/webapps`. JA OLE OIkEASSA HAKEMISTOSSA.

Tämä saattaa kestää jonkin aikaa. Sovellus voidaan avata osoitteesta localhost:8080/geoserver



