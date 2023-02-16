---

Web-palveluita ja niiden kuormituksen tasausta varten järjestelmään lisättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen

![jou](https://github.com/MiroPohjankukkaKoulu/JTukiTynnyri/blob/main/docs/pictures/NGINX-pirros.png)

Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen **http** ja **https** portteihin. Palvelimelle voidaan sijoittaa yksinkertaisia staattisia www-sivuja.Dynaamiset esim. tieotkantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle. NGINX-palvelinjakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpoikaan dynaamisista www-palvelimista ei tukehdu internetistä tuleviin sivupyyntöihin. Suoraa liikennettä internetistä ei sallita näihin palvelimiin.

Tässä ratkaisussa NGINX-palvelin toimii ns. reverse proxy -palvelimena
