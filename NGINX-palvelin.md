![jou](https://github.com/MiroPohjankukkaKoulu/JTukiTynnyri/blob/main/docs/pictures/NGINX-pirros.drawio.png)---

Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen

![jou](https://github.com/MiroPohjankukkaKoulu/JTukiTynnyri/blob/main/docs/pictures/NGINX-pirros.drawio.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen **http** ja **https** portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja.Dynaamiset esim. tieotkantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle. NGINX-palvelinjakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpoikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä ei sallita näihin palvelimiin.

Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena

---

## Taustapalvelimet
Kuormituksen tasausta varten luotiin 2 kpl apache 2 -webpalvelinta. Ensimmäinen palvelin on **Debian 11**, toinen **Linux Mint 21 Vanessa**.
Apache-2 palvelinten konfiguraatiotiedostojen ja www -root hakemistojen polut ilmenevät seuraavasta taulukosta:

|Palvelin|Heakemisto tai tiedosto|Polku|
|---|---|---|
|www1|www root|var/www/html|
|www1|geo-hakemisto|var/www/html/geo|
|www1|apache 2 conf|etc/apache2/apache2.conf|
|www1|port.conf|etc/apache2/port.conf|

|Palvelin|Heakemisto tai tiedosto|Polku|
|---|---|---|
|www2|www root|var/www/html|
|www2|geo-hakemisto|var/www/html/geo|
|www2|apache 2|etc/apache2/apache2.conf|
|www2|port.conf|etc/apache2/port.conf|

Sitten asensimme webmin molempiin koneisiin.
Ensin menimme linux minttiin ja sinne komentokehotteeseen kirjoitimme:

1. `sudo nano /etc/apt/sources.list`

2. nanoon lisäsimme `deb http://download.webmin.com/download/repository sarge contrib`

3. `wget -q -O- http://www.webmin.com/jcameron-key.asc | sudo apt-key add`

4. `sudo apt update`, `sudo apt install webmin`

5. Jos ei toimi koita ` sudo apt install gnupg2`



Sitten debianiin:

1. `apt install curl`

2. `curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh`

3. `sh setup-repos.sh`

4. `apt-get install webmin`

Muista olla pääkäyttäjällä (`su`)

|Palvelu|Portti|
|---|---|
|Webmin|10000|
|http|80|
|https|443|