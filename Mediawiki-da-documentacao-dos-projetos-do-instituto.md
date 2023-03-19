Para a instalação do MediaWiki, usamos a pasta /var/www/addressforall.org/mediawiki que é um link simbólico para /var/www/osm.codes/mediawiki.

As duas pastas tem entradas distintas no nginx: /etc/nginx/sites-enabled/addressforall.org e /etc/nginx/sites-enabled/osm.codes

Para a instalação ou reinstalação precisa modificar as regras do nginx do php de:
```
location ~ ^/w/(index|load|api|thumb|opensearch_desc|rest|img_auth)\.php$ {
``` 
para
```
location ~ .php$ {
```
Depois de instalar ou reinstalar, voltar a configuração original