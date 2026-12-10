# Configuració bàsica d'un servidor web
**Mòdul:** Serveis de Xarxa i Internet  
**Cicle:** Administració de Sistemes Informàtics en Xarxa

---

## Configuració servidor web

* Directori arrel dels documents.
* Índexs per defecte, com ara `index.html`.
* Port i adreça d'escolta.
* Llistat de directoris i permisos d'accés.
* Noms de domini i registres virtuals.
* Xifrat TLS i certificats.
* Mòduls, redireccions i fitxers de registre.

L'exemple següent correspon a Apache; la sintaxi varia segons el servidor.

---

## Exemple bàsic d'Apache

```apache
Listen 80

<VirtualHost *:80>
    ServerName www.exemple.cat
    DocumentRoot /srv/www/exemple
    DirectoryIndex index.php

    <Directory /srv/www/exemple>
        Require all granted
    </Directory>

    ErrorLog /var/log/apache2/exemple-error.log
    CustomLog /var/log/apache2/exemple-access.log combined
</VirtualHost>
```

* `DocumentRoot`: contenidor principal dels recursos.
* `Require`: política d'accés del directori.
* Els registres separen errors i accés.

---

## Mòduls del servidor web

Un mòdul amplia o modifica les capacitats del servidor.

Exemples habituals a Apache:

* `rewrite`: reescriptura i redirecció d'URL.
* `ssl`: HTTPS i configuració TLS.
* `headers`: modifica o afegeix capçaleres.
* `proxy`: proxy directe o invers.
* `auth_basic` i `authz_*`: autenticació i autorització.
* `cgi` o `fcgid`: execució d'aplicacions.

Cal activar només els mòduls necessaris i verificar dependències i configuració.

---

## Configuració d'Apache

En Debian i Ubuntu, la configuració principal és a `/etc/apache2/`:

```text
/etc/apache2/
├── apache2.conf          configuració principal
├── ports.conf            ports d'escolta
├── mods-available/       mòduls disponibles
├── mods-enabled/         mòduls activats (enllaços)
├── conf-available/       fragments de configuració disponibles
├── conf-enabled/         fragments activats (enllaços)
├── sites-available/      VirtualHosts disponibles
└── sites-enabled/        VirtualHosts activats (enllaços)
```

Els directoris `*-available` guarden fitxers de configuració; `*-enabled` acostumen a contenir enllaços simbòlics als que estan activats. 

El contingut web sol anar a `/var/www/` o `/srv/www/`, no dins de `/etc/apache2/`.

Note:
Aquesta disposició és pròpia de Debian i Ubuntu. En altres distribucions, per exemple Rocky Linux o Fedora, la configuració acostuma a estar sota `/etc/httpd/`.

---v

### Sites: configurar i activar un lloc

1. Crea un fitxer per al VirtualHost a `/etc/apache2/sites-available/exemple.conf`.
2. Defineix-hi `ServerName`, `DocumentRoot`, permisos i registres.
3. Activa'l amb l'ordre `a2ensite`.
4. Valida la configuració i recarrega Apache.

```bash
sudo a2ensite exemple.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

* `a2ensite` activa el lloc creant un enllaç a `sites-enabled/`.
* `sudo a2dissite exemple.conf` el desactiva sense esborrar-ne el fitxer.
* Evita editar manualment els enllaços de `sites-enabled/`.

---v

### Activar mòduls i configuracions

Els fitxers disponibles i activats segueixen el mateix patró:

```bash
sudo a2enmod rewrite
sudo a2dismod rewrite
sudo a2enconf charset
sudo a2disconf charset
```

* `a2enmod` i `a2dismod` activen i desactiven mòduls.
* `a2enconf` i `a2disconf` activen i desactiven fragments de `conf-available/`.
* L'activació crea o elimina enllaços als directoris `*-enabled/`.
* Alguns mòduls requereixen instal·lar primer un paquet i activar dependències.

---v

### Validar i aplicar canvis

Fes servir aquest flux després de modificar la configuració:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
sudo systemctl status apache2
```

* Recarrega només si el test indica `Syntax OK`.
* `reload` aplica la configuració sense aturar les connexions existents quan és possible.
* Si el servei falla, consulta els registres, per exemple `/var/log/apache2/error.log`.

---

## Allotjament virtual

Permet simular diversos llocs sobre un mateix servidor.

Avantatges:

* Aprofitament de la màquina i dels recursos de xarxa.
* Centralització de certificats i administració.
* Separació de logs i polítiques per lloc.
* Major flexibilitat i menor cost.

Hi ha tres mecanismes principals i combinacions: IP, nom i port.

---v

### Virtual host basat en IP

* Cada lloc té una adreça IP diferent.
* El servidor selecciona el lloc segons la destinació IP.
* Es pot configurar amb diverses targetes o adreces `IP alias`.

```apache
<VirtualHost 192.0.2.10:80>
    ServerName www.un.cat
    DocumentRoot /srv/www/un
</VirtualHost>
```

Era habitual quan no existia un mecanisme per identificar el nom dins HTTP.

note: la identificació actualment es fa amb la capçalera host:

---v

### Virtual host basat en noms

* Diversos dominis comparteixen una mateixa IP i port.
* El navegador envia el nom a la capçalera `Host`.
* El servidor tria el virtual host corresponent.

```http
GET / HTTP/1.1
Host: www.exemple.cat
```

```apache
<VirtualHost *:80>
    ServerName www.exemple.cat
    DocumentRoot /srv/www/exemple
</VirtualHost>
```

És el tipus més habitual quan hi ha adreces IPv4 o IPv6 compartides.

Note:
Amb HTTPS, SNI permet enviar el nom al protocol TLS i seleccionar el certificat, sempre que el client el suporti.

---v

### Virtual host basat en ports

* Cada lloc escolta en una IP i/o port diferent.
* Cal indicar el port a la URL si no és 80 o 443.

```text
http://servidor.exemple.cat:8080/
https://servidor.exemple.cat:8443/
```

```apache
Listen 8080
<VirtualHost *:8080>
    DocumentRoot /srv/www/portal
</VirtualHost>
```

És menys transparent i pot requerir regles específiques de tallafocs i proxy.

---

## Registre i monitoratge 

El servidor produeix diversos tipus de dades:

* Registre d'accés: peticions, IP, hora, estat i bytes.
* Registre d'errors: diagnòstic i fallades.
* Mètriques de rendiment: latència, càrrega i ús de recursos.
* Supervisió de disponibilitat i certificats.
* Auditoria d'autenticacions i canvis.

L'accés i els registres han de protegir-se contra modificacions i dades personals excessives.

---v

## Exemple de registre d'accés

```text
192.0.2.15 - - [30/Nov/2026:10:15:31 +0100]
"GET /index.html HTTP/1.1" 200 1180
"https://www.exemple.cat/" "Mozilla/5.0"
```

Permet calcular:

* Recursos més consultats.
* Codis d'error i incidències.
* IP i agents d'accés.
* Volum i pics de trànsit.
* Possibles patrons sospitosos.

Cal respectar la normativa de privacitat i el criteri de conservació.

---

## Idees clau

* Apache separa la configuració principal, els ports, els mòduls, els fragments i els VirtualHosts.
* A Debian i Ubuntu, `mods-enabled/`, `conf-enabled/` i `sites-enabled/` contenen els enllaços als elements activats.
* `DocumentRoot` indica les dades que serveix un lloc i `Require` controla qui pot accedir-hi.
* Els mòduls i VirtualHosts s'han d'activar amb les eines pròpies i validar abans de recarregar.
* `apache2ctl configtest` i els registres d'errors són bàsics per diagnosticar i aplicar canvis amb seguretat.
* Els servidors registren els accessos als recursos i els errors, els quals permeten monitorar el servei web.

---

## Referències

* [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
* [Apache: Virtual Host Documentation](https://httpd.apache.org/docs/2.4/vhosts/)
* [Apache: Core and Main Configuration](https://httpd.apache.org/docs/2.4/mod/core.html)
* [Debian: Apache2 Configuration](https://wiki.debian.org/Apache/)
* [Ubuntu Server: HTTPD - Apache2 Web Server](https://documentation.ubuntu.com/server/how-to/web-services/apache2-installation/)

---

# Gràcies!

**Preguntes i debat**

* Quina diferència hi ha entre `sites-available/` i `sites-enabled/`?
* Per què convé executar `apache2ctl configtest` abans de recarregar el servei?
* Quin tipus de virtual host s'utilitza habitualment quan diversos dominis comparteixen una IP?
