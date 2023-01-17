# Järjestelmä Ympäristö

***

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalla.
Sen rakenne on seuraava:

![JTVerkko_koko_A4 drawio](https://user-images.githubusercontent.com/122879700/212892664-d72f43a3-70dc-49e3-8960-733b89d600b6.png)

## JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _JTAD1.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite: `192.168.192.10`

|Asetus|Arvo|
|---|---|
Keskusmuisti |4 GB
Ytimet | 4
Levytila | 60
Verkkokortti | VMNet 2 (Host only)

Käyttöjärjestelmänä on Windows Server 2022 Stantard

***

## JTAD2

Järjestelmän toinen hakemistopalvelin on nimeltään _JTAD2.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite: `192.168.192.11`

|Asetus|Arvo|
|---|---|
Keskusmuisti |4 GB
Ytimet | 4
Levytila | 60
Verkkokortti | VMNet 2 (Host only)

Käyttöjärjestelmänä on Windows Server 2019 Stantard