Baseada em
* https://wiki.addressforall.org/doc/Manuten%C3%A7%C3%A3o
* https://stackoverflow.com/a/8771896/287948

## Reinstalar o site ##
* Nginx: alterar o parâmetro temporariamente, da configuração do php 
```
de
location ~ ^/w/(index|load|api|thumb|opensearch_desc|rest|img_auth)\.php$ {
para
location ~ (index|load|api|thumb|opensearch_desc|rest|img_auth)\.php {
```
* Instalação padrão com os arquivos em /w
* Voltar a configuração do nginx
* Editar LocalSetings.php
```
$wgScriptPath = "/w";
$wgArticlePath = "/doc/$1";
$wgUsePathInfo = true;

```
Referencia: https://www.mediawiki.org/wiki/Manual:Short_URL
## Extensões para instalar
...

## Atualizações realizadas na LocalSettings

* Nome do site: `$wgSitename = "Wiki AddressForAll";`
* Namespace padrão para página-meta (páginas que tratam do próprio wiki): `$wgMetaNamespace = 'AddressForAll';`
* ....


```php
...
```