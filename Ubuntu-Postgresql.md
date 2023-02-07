# Latasin postgresql oletus asetuksilla ubuntu repositorystä, apt-get komennolla.
***

Sitten piti configuroida muutama asetus eri tavalla paikoista: `/etc/postgresql/14/main/postgresql.conf`  sekä  `/etc/postgresql/14/main/pg_hba.conf`
```
** # Ensin mennään cd komennolla oikeaan paikkaan. esim: **
`sudo cd /etc`
`sudo cd postgresql`
`sudo cd 14`
`sudo cd main`
`sudo cd postgresql.conf`
`sudo nano postgresql.conf`

# siellä connection settings kohta "#listen_addresses = "local host"" muutetaan: listen_addresses = "*" (risuaita alusta pois sekä viimeneinen osa muutetaan tähteen.)
# sekä connection settings kohta "#superuser_reserved_connections = 3" muutetaan: superuser_reserved_connections = 3 (risuaita pois)


```