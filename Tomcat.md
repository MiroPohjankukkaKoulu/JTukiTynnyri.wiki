# TomCat asennuksia
---
## Java-pohjaiset web-plavelut
Apache on luonut java sovelluksia tukevan Tomcat web.palvelimen. sen suosio on vähentynyt viimeaikoina, kun uset organisaatiot ovat siirtyneet Docker-sovelluksiin.

## Geoserver
paikkatietojen jakamiseen ja karttojen katseluun käytetään usein GeoServer-palvelinta. Sen voi asentaa suoraan tai lisätä sen tomcat sovelluksena. Seuraavassa esimerkissä on asennusohje Tomcat-9-palvelimeen. ALkuperäinen ohje löytyy: https://itslinuxfoss.com/how-to-install-tomcat-nine-on-debian-eleven/

##Asennus ohje:
Ensin java asennetaan `sudo apt install default-jdk`

Sitten tomcat9 `sudo apt install tomcat9 -y`

Sittenluodaan tomcat9 niminen ryhmä `sudo groupadd tomcat9`, Sitten käyttäjä ryhmään `sudo useradd -s /bin/false -g tomcat9 -d /etc/tomcat9 tomcat9`

Sitten käynnistä tomcat `sudo systemctl start tomcat9`, Voit tarkistaa menikö päälle `sudo systemctl status tomcat9`

Sitten muokkaamme xml tiedostoa nanon kanssa `sudo nano /etc/tomcat9/tomcat-users.xml`, sinne lisäämme loppuun, rivin "/tomcat-users" yläpuolelle tekstin
```
<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="itsfoss" password="mypassword" roles="admin,admin-gui,manager,manager-gui"/>
```

Sitten käynnistetään sovellusuudelleen `sudo systemctl restart tomcat9`