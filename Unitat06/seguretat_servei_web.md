# Seguretat del servei web

**Mòdul:** Serveis de Xarxa i Internet  
**Cicle:** Administració de Sistemes Informàtics en Xarxa

---

## Seguretat del servei web

#### **HTTP no és un protocol segur**
* L'intercanvi d'informació es realitza en text pla.
* Els mecanismes d'autenticació com Basic i Digest no són segurs.
* No hi ha mecanismes per garantir la identitat.
* Es possible el robatori o falsificació de cookies

#### **CLIENTS i SERVIDORS web tenen vulnerabilitats**
* Els software clients i servidors webs tenen vulnerabilitats

#### **APLICACIONS WEB tenen vulnerabilitats**
* Les aplicacions web tenen vulnerabilitats que comprometen la pròpia aplicació, les dades d'usuari i els
sistemes i xarxes que intervenen en el seu funcionament.

---v

### Amenaces web comunes

* **Sniffing:** captura de dades en canals HTTP.
* **MitM i spoofing:** impostació d'identitat o intermediació.
* **Robatori de cookies:** ús il·legítim de sessions.
* **XSS:** codi injectat que s'executa al navegador.
* **SQL injection:** manipulació de consultes SQL.
* **CSRF:** acció no desitjada per un usuari autenticat.
* **Denegació de servei:** saturació de recursos.

Les defenses combineixen codi segur, configuració, actualitzacions i monitorització.

---v

### Amenaces i contramesures

| Amenaça | Conseqüència | Contramesures |
|---|---|---|
| **Sniffing** | Captura de dades i contrasenyes | HTTPS/TLS, HSTS i desactivar HTTP on sigui possible. |
| **MitM i spoofing** | Suplanta un servidor o modifica el trànsit | Certificats vàlids, cadena de confiança, validació del nom i protecció DNS. |
| **Robatori de cookies** | Suplantació de sessió | `Secure`, `HttpOnly`, `SameSite`, caducitat curta i regeneració de sessió. |
| **XSS** | Execució de codi al navegador | Validació i escapada de sortides, CSP i no desactivar proteccions del navegador. |
| **SQL injection** | Consulta o modificació no autoritzada de dades | Consultes parametritzades, privilegis mínims i validació d'entrades. |
| **CSRF** | Acció no desitjada amb la sessió de l'usuari | Tokens CSRF, `SameSite` i validació de l'origen. |
| **Denegació de servei** | Indisponibilitat del servei | Limitació de trànsit, reserves de recursos, filtres i redundància. |
| **Vulnerabilitats de servidor o client** | Execució remota o compromís del sistema | Actualitzacions, configuració segura i mínim nombre de mòduls actius. |

Les contramesures funcionen millor combinades: el xifrat protegeix el transport, però no substitueix un aplicatiu segur ni una configuració actualitzada.

---v

### Seguretat de les aplicacions web

No és suficient xifrar el canal.

Els errors d'aplicació poden exposar usuaris i sistemes encara amb HTTPS.

#### **IMPORTANT** tenir en compte:
* Validar totes les entrades i sortides.
* Usar consultes parametritzades contra SQL injection.
* Escapar dades i aplicar una política CSP contra XSS.
* Protegir contra CSRF i pujada de fitxers.
* Aplicar permisos mínims i actualitzar dependències.
* Separar aplicació, bases de dades i credencials.

---

## Per què HTTPS?

#### HTTP transmet informació sense protecció de xarxa, vulnera:

* Confidencialitat
* Integritat
* Autenticitat

#### HTTPS executa HTTP sobre **TLS**.

* Xifra el trànsit entre navegador i servidor.
* Detecta modificacions.
* Usa certificats per validar l'identitat del servei.

#### El port per defecte és **443/TCP**.

---v

### Handshake TLS simplificat

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Servidor
    C->>S: Proposa versions i algorismes
    S->>C: Certificat i paràmetres seleccionats
    C->>C: Valida la cadena i el nom
    C->>S: Genera secret compartit segurs
    S-->>C: Confirmació de la sessió TLS
    C->>S: Peticions HTTP xifrades
```

TLS usa criptografia asimètrica per establir autenticitat i, normalment, criptografia simètrica per les dades.

---v

### Certificats digitals

Un certificat vincula una clau pública amb una identitat.

Conté, entre altres dades:

* Nom o noms DNS coberts (`SAN`).
* Clau pública i algoritmes.
* Emissor i subjecte.
* Període de validesa.
* Signatura de l'autoritat emissora.

Els certificats poden ser públicament reconeguts o de confiança interna, segons l'autoritat i el context.

Note:
A partir de 2026 convé insistir en automatitzar la renovació i controlar els SAN; els certificats caducats poden deixar un servei fora de servei.

---v

### Autoritat de certificació i cadena de confiança

1. El lloc genera una clau privada i una sol·licitud CSR.
2. Una autoritat de certificació (CA) valida i emet el certificat.
3. El servidor envia certificat i cadena intermèdia.
4. El navegador valida signatura, validesa i nom DNS.

Serveis públics coneguts: Let's Encrypt, DigiCert i altres CA.

Per a entorns privats es pot crear una PKI pròpia i distribuir les arrels de confiança.

---v

### Configuració HTTPS a Apache

```apache
<VirtualHost *:443>
    ServerName www.exemple.cat
    DocumentRoot /srv/www/exemple

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/exemple.crt
    SSLCertificateKeyFile /etc/ssl/private/exemple.key
</VirtualHost>
```

* Activa el mòdul `ssl`.
* Protegeix permisos i còpies de la clau privada.
* Redirigeix HTTP a HTTPS quan sigui apropiat.
* Deshabilita protocols i suites obsolets.

---

## Registre i monitorització

El servidor produeix diversos tipus de dades:

* Registre d'accés: peticions, IP, hora, estat i bytes.
* Registre d'errors: diagnòstic i fallades.
* Métriques de rendiment: latència, càrrega i ús de recursos.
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

## Pràctica suggerida: diagnòstic HTTP

```bash
curl -i http://www.exemple.cat/
curl -I https://www.exemple.cat/
curl -v https://www.exemple.cat/
openssl s_client -connect www.exemple.cat:443 -servername www.exemple.cat
```

Comprovacions:

* Estat, redireccions i capçaleres.
* Tipus MIME i memòria cau.
* Certificat, cadena i nom DNS.
* Virtual host que respon.
* Logs d'accés i d'error.

---

## Idees clau

* HTTP transmet en clar i no garanteix per si sol la identitat, la integritat o la confidencialitat.
* HTTPS combina HTTP amb TLS i usa certificats digitals per autenticar el servidor.
* TLS protegeix el trànsit, però no substitueix l'aplicació segura ni la configuració actualitzada.
* Les contramesures han de cobrir XSS, injeccions SQL, CSRF, robatori de sessions i vulnerabilitats del servidor.
* Les claus privades, els certificats i els registres s'han de protegir i monitoritzar.

---

## Referències

* [MDN: HTTPS](https://developer.mozilla.org/docs/Glossary/HTTPS)
* [W3C: Web Security](https://www.w3.org/Security/)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [OWASP: Transport Layer Protection](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
* [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
* [Apache: SSL/TLS and Virtual Hosts](https://httpd.apache.org/docs/2.4/ssl/)

---

# Gràcies!

**Preguntes i debat**

* Quines propietats aporta TLS i quines depenen del desenvolupament de l'aplicació?
* Per què un certificat és necessari però no suficient per garantir la seguretat d'una aplicació?
* Quines dades dels registres cal protegir i quant de temps conservar?
