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

|Asetus|Arvo|
|---|---|
Device name | JTAD1
Processor | Intel(R) Core(TM) i5-9500 CPU @ 3.00GHz   3.00 GHz  (4 processors)
Installed RAM | 4,00 GB
Device ID | 218211F6-E347-4415-9230-F2810133F766
Product ID | 00454-10000-00001-AA205
System type | 64-bit operating system, x64-based processor

### Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit:

1. Active Directory Domain Services (**ADDS**)
2. Domain Name Services (**DNS**)

ADDS:n asetukset ovat seuraavat:

```powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "sysmaintenance.intra" `
-DomainNetbiosName "SYSMAINTENANCE" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```

AD palautus salasana: Q2werty

AD-asennus luo myös DNS-Palvelimen, siihen lisätään **forvarder**-asetukset luokan DNS-Palvelimiin.

Forwarder-palvelimina toimivat Rasekon sisäiset DNS-Palvelimet: `10.66.0.2` ja `10.66.0.3`

DNS-vyöhykkeet ovat seuraavat:


|Asetus|Arvo|
|---|---|
UseRootHint        | True
Timeout(s)         | 3
EnableReordering   | True
IPAddress          | `10.66.0.2`, `10.66.0.3`
ReorderedIPAddress | `10.66.0.2`, `10.66.0.3`

Manuaalisesti rekisteröidyt osoitteet :

|DNS-Nimi|IP Osoite|
|---|---|
JTAD1|`192.168.192.10`
JTAD2|`192.168.192.11`
LinuxTesti|`192.168.192.60`
postgresql|`192.168.192.50`

# PostgreSQL-tietokantapalvelin
**ADMINWS**-koneeseen on asennetu PostSQL 15 **EDB**-jakeluna. Palvelimeen tehtiin seuraavat asetukset:

* Datahakemisto C:\Program Files\PostgreSQL\15\data
* Windows-palvelutunnus postgres
* Pääkäyttäjä postgres
* Salasana Q2werty
* TCP-portti 5432
* PGBouncer-portti 6432
* PGagentti 
* PostGIS-laajennus
* Ajurit: JDBC, ODBC 64 b sekä .net

Palvelua varten DNS-palvelimelle luotiin aliastietue postgreSQL.sysmaintenance.intra

Palvelimeen sallitaan liikenne kaikista verko `192.168.192.0/24` osoitteista. Windows palomuuriin on tehty sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osoitteista.

Yhteyksien sallimiseksi `pg_hba.conf` tiedostoon lisättiin sääntö:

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