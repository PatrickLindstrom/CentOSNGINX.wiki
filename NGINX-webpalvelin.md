# Web-palvelin
Www-palvelimeksi asennettiin NGINX 1.14



Varsinainen asennus tapahtui seuraavalla komennolla:

```
sudo yum install nginx

```
Palvelin vaatii manuaalisen käyttöönoton komennolla:

```
sudo systemctl enable nginx

```
Palvelin käynnistetään komennolla:

```
sudo systemctl start nginx

```
Palvelimen statuksen voi tarkistaa komennolla:

```
sudo systemctl status nginx

```

## Hakemistot
Web-sivujen juurihakemisto on `/usr/share/nginx/html` ja asetukset löytyvät `/etc/nginx/nginx.conf ` -tiedostosta.