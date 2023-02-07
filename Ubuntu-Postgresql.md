# Latasin postgresql oletus asetuksilla ubuntu repositorystä, apt-get komennolla.
***

Sitten piti configuroida muutama asetus eri tavalla paikoista: `/etc/postgresql/14/main/postgresql.conf`  sekä  `/etc/postgresql/14/main/pg_hba.conf`
```
** # Ensin mennään cd komennolla oikeaan paikkaan. esim: **
`cd /etc`
`cd postgresql`
`cd 14`
`cd main`
`sudo nano postgresql.conf`

# siellä connection settings kohta "#listen_addresses = "local host"" muutetaan: listen_addresses = "*" (risuaita alusta pois sekä viimeneinen osa muutetaan tähteen.)
# sekä connection settings kohta "#superuser_reserved_connections = 3" muutetaan: superuser_reserved_connections = 3 (risuaita pois)

** # jos olet viellä main hakemiston alla, tee seuraava: **

`sudo nano pg_hba_conf`

# kun liikut näkymää vähän alaspäin vastaan tulee sinisen tekstin jälkeen pätkiä valkoista tekstiä. Sieltä lisää tämä:

** # Allow connections from local network
host    all             all             192.168.192.0/24        scram-sha-256 **

IPV6 tekstirivien alapuolelle.



```