# Protocol HTTP

**Mòdul:** Serveis de Xarxa i Internet  
**Cicle:** Administració de Sistemes Informàtics en Xarxa

Note:
Presentació basada en Protocol_HTTP.pptx, amb exemples actualitzats i aclariments sobre cookies i versions HTTP.

---

## Objectius

En acabar, hauràs de poder:

* Descriure l'intercanvi HTTP entre un client i un servidor.
* Reconèixer les parts d'una petició i d'una resposta.
* Identificar mètodes, capçaleres i codis d'estat bàsics.
* Explicar per a què serveixen les cookies i com es transmeten.
* Reconèixer els atributs de seguretat i les implicacions de privacitat.
* Situar les principals versions d'HTTP.

---

## Què és HTTP?

**HTTP** (*Hypertext Transfer Protocol*) és un protocol d'aplicació per intercanviar recursos web entre clients i servidors.

* S'utilitza per demanar i lliurar pàgines, imatges, dades i altres recursos.
* És la base de les interaccions entre navegadors, servidors i APIs web.
* HTTPS és HTTP protegit amb TLS.

---v

## Model client-servidor

```mermaid
sequenceDiagram
    participant C as Client / navegador
    participant S as Servidor web
    C->>S: Petició HTTP (request)
    S-->>C: Resposta HTTP (response)
    Note over C,S: El recurs pot ser HTML,<br/>una imatge, JSON o un fitxer
```

* El client inicia la petició.
* El servidor processa la petició i retorna una resposta.
* El navegador interpreta el contingut rebut i el presenta a l'usuari.

---v

## Característiques d'HTTP

* **Sense estat:** cada petició és independent; HTTP no recorda per si sol les peticions anteriors.
* **Extensible:** les capçaleres permeten afegir metadades i funcionalitats.
* **Mètodes:** indiquen l'acció que es vol fer sobre un recurs.
* **No xifrat per si sol:** HTTP sense TLS no protegeix la confidencialitat ni la integritat del trànsit.

Note:
HTTP/1.x utilitza missatges amb línies de text. HTTP/2 i HTTP/3 transporten els mateixos conceptes semàntics en trames binàries.

---

## Com funciona HTTP?

1. Amb el navegador se selecciona un enllaç (URL).
2. El navegador descodifica la URL
   * Identifica protocol
   * Identifica el nom de domini
   * Identifica l’objecte requerit del servidor
3. S’estableix la connexió TCP al port corresponent
4. Es realitza la petició al servidor ***(request)***
   * (GET, POST …)
   * A l’objecte reque
5. Es retorna la resposta al client ***(response)***
   * Estat de la resposta
   * Tipus d’objecte (MIME)
   * Objecte requerit
6. Es tanca la connexió.

---v

### Dos tipus de missatge

* Petició (*request*)

![petició](img/missatge_peticio.png)

* Resposta (*response*) |

![petició](img/missatge_resposta.png)

---v

### Estructura dels missatges HTTP 

</br>

| Missatge petició *`(Request)`*      | Missatge Resposta *`(Response)`*         |
|---|---|
| Metode HTTP + paràmetres              | Resultat sol·licitut                   |
| Cabeçaleres de sol·licitud            | Cabeçaleres de resposta                |
| (línia en blanc)                      | (línia en blanc)                       |
| Cos de la sol·licitud </br>(opcional) |  Cos de la sol·licitud </br>(opcional) |

---

## Missatge petició *`(Request)`*

Estructura d'una peticio

```text
Línia inicial de petció
Capçaleres
Línia en blanc
Cos opcional
```

Exemple:

![resposta](img/missatge_peticio.png)

---v

### Línia inicial de la petició

* Mètode HTTP:
   
  (Ex. GET, POST, PUT, DELETE).

* Ruta o URL: Especifica el recurs 
  
  (Ex. /index.html).

* Versió HTTP: 

  (Ex. HTTP/1.1 o HTTP/2).

Exemple:
```http
GET /index.html HTTP/1.1
```

---v

### Capçaleres de petició

Les capçaleres aporten informació addicional sobre la petició.

```http
Host: www.exemple.cat
User-Agent: Mozilla/5.0
Accept: text/html,application/json
Accept-Language: ca
```

Exemples:

* `Host`: nom del lloc demanat.
* `User-Agent`: informació sobre el client.
* `Accept`: formats de resposta acceptats.
* `Accept-Language`: llengües preferides.
* `Authorization`: credencials o testimoni d'accés.

---v

### Cos de la petició

El cos és opcional i pot contenir dades que el client envia al servidor, per exemple amb `POST` o `PUT`.

```http
POST /api/cursos HTTP/1.1
Host: www.exemple.cat
Content-Type: application/json

{"nom":"HTTP","nivell":"inicial"}
```

* `Content-Type` descriu el format del cos.
* Les credencials i les dades sensibles s'han d'enviar protegides amb HTTPS.

---v

### Mètodes habituals

| Mètode | Ús habitual |
|---|---|
| `GET` | Obtenir un recurs |
| `POST` | Enviar dades o demanar que es processin |
| `PUT` | Crear o substituir un recurs |
| `DELETE` | Eliminar un recurs |

El significat concret depèn del servei. Les operacions que canvien dades han d'estar protegides per autenticació i autorització quan calgui.

---

## Missatge resposta *`(Response)`*

Estructura d'una resposta

```text
Línia d'estat 
Capçaleres
Línia en blanc
Cos opcional
```

Exemple:

![resposta](img/missatge_resposta.png)

---v

### Línia d'estat

La línia d'estat d'HTTP/1.1 té aquesta forma:

* Versió HTTP: 

  (Ex. HTTP/1.1)

* Codi d'estat: 

  (Ex. 200, 404, 500)

* Missatge de l'estat: Descripció breu 
  
  (Ex. OK, Not Found)

Exemple:
```http
HTTP/1.1 200 OK
```

---v

## Codis d'estat HTTP

| Rang | Significat | Exemples |
|---|---|---|
| **2xx** | Èxit | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** | Redirecció | `301`, `302`, `307`, `308` |
| **4xx** | Error del client | `400`, `401`, `403`, `404`, `405` |
| **5xx** | Error del servidor | `500`, `502`, `503`, `504` |

* `401 Unauthorized`: cal autenticar-se.
* `403 Forbidden`: l'accés està prohibit encara que la identitat sigui coneguda.
* `404 Not Found`: el recurs no existeix o no es revela.


---v

### Capçaleres de resposta

Les capçaleres descriuen el resultat i el contingut que retorna el servidor.

```http
Content-Type: text/html; charset=utf-8
Cache-Control: max-age=300
Content-Length: 123
```

* `Content-Type`: format del contingut.
* `Cache-Control`: instruccions de memòria cau.
* `Content-Length`: longitud del cos, quan s'indica.
* `Set-Cookie` i `Cookie`: establiment i tramesa de cookies.
* `Location`: destí d'una redirecció.

---v

### Cos de la resposta

El cos conté el recurs retornat, si n'hi ha.

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<!doctype html>
<html lang="ca">
  <body>Benvingut!</body>
</html>
```

El contingut també pot ser JSON, una imatge, àudio, vídeo o un altre tipus de recurs.

---

## Memòria cau HTTP

La memòria cau desa respostes perquè es puguin reutilitzar i reduir trànsit i latència.

* Navegadors i proxies poden mantenir còpies de les respostes.
* `Cache-Control` i `Expires` indiquen durant quant de temps una resposta es pot reutilitzar.
* `ETag` i `Last-Modified` permeten revalidar una còpia quan pot haver quedat obsoleta.
* Si no hi ha canvis, el servidor pot respondre `304 Not Modified` sense tornar a enviar el cos.
* `no-store` evita desar una resposta a la memòria cau.


---

## Connexions persistents

| Versió | Connexió i concurrència | Millora principal |
|---|---|---|
| **HTTP/1.0** | Tancava la connexió després de cada intercanvi per defecte; `Keep-Alive` es podia negociar. | Reutilitzar una connexió estalvia establiments TCP repetits. |
| **HTTP/1.1** | Connexions persistents per defecte; les peticions comparteixen una connexió TCP. | Redueix handshakes; el pipelining és poc utilitzat. |
| **HTTP/2** | Connexió TCP persistent amb múltiples fluxos multiplexats. | Diverses peticions/respostes alhora i capçaleres comprimides amb HPACK. |
| **HTTP/3** | Connexió QUIC persistent amb fluxos multiplexats independents. | La pèrdua de paquets d'un flux no bloqueja els altres; capçaleres comprimides amb QPACK. |

En HTTP/1.1, `Connection: close` demana tancar la connexió després de la resposta. HTTP/2 i HTTP/3 gestionen la connexió de manera diferent i no utilitzen aquesta capçalera hop-by-hop.

note: Una connexió persistent es manté oberta per transportar diverses peticions i respostes, evitant establir una connexió nova cada vegada.

---

## Cookies: què són?

Definició:

> Una **cookie** és una petita dada que el servidor pot demanar al navegador que desi i torni a enviar en peticions posteriors.

Utilitat:

* Sovint s'utilitza per associar peticions amb una sessió.
* També pot recordar preferències o opcions del lloc.
* El navegador aplica les regles de domini, ruta, caducitat i seguretat de cada cookie.
  
Exemple:

```json
session_id=abc123; expires=Fri, 01-Jan-2025 12:00:00 GMT; path=/; secure
```

Note:
Una cookie és una dada gestionada pel navegador; no cal entendre-la necessàriament com un fitxer de text visible per a l'usuari.

---v

### Per a què s'utilitzen?

* **Sessions:** mantenir l'estat d'una sessió d'usuari.
* **Preferències:** recordar llengua o configuració de visualització.
* **Analítica:** mesurar l'ús d'un lloc, subjecte a la configuració i normativa aplicables.
* **Personalització:** adaptar contingut o funcionalitats.

Les cookies no són l'única manera de conservar informació entre peticions.

note: Sessions al servidor, sessionStorare i localStorage guardat al navegador, IndexDB, a la URL o camps ocults del formulari ...

---v

### Tipus de cookies: finalitat

| Tipus | Finalitat | Exemple |
|---|---|---|
| Essencials | Funcions necessàries del lloc | Sessió o cistella de compra |
| Funcionals | Desar preferències | Llengua escollida |
| Analítiques | Mesurar l'ús del lloc | Estadístiques de visites |
| Publicitàries | Gestionar publicitat o seguiment | Preferències d'anuncis |

La classificació i els requisits de consentiment depenen de la finalitat i de la normativa aplicable.

---v

### Tipus de cookies: durada i origen

| Criteri | Tipus | Descripció |
|---|---|---|
| Durada | De sessió | Normalment s'eliminen en acabar la sessió del navegador |
| Durada | Persistents | Es conserven fins a una data o durada definida |
| Origen | Pròpies | Associades al lloc que visita l'usuari |
| Origen | De tercers | Associades a un servei d'un altre domini |

El comportament concret també depèn de la configuració i les polítiques del navegador.

---v

### Com viatja una cookie?

<!-- .slide: class="mermaid-left" -->
```mermaid
sequenceDiagram
    participant C as Navegador
    participant S as Servidor
    C->>S: Petició HTTP
    S-->>C: Resposta amb Set-Cookie
    Note over C: Desa la cookie segons els seus atributs
    C->>S: Petició posterior amb Cookie
```

El navegador només l'envia quan la petició coincideix amb les condicions de domini, ruta, seguretat i altres atributs.

---v

### Intercanvi amb cookies

El servidor pot establir una cookie a la resposta:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

En una petició posterior, el navegador la pot enviar:

```http
GET /profile HTTP/1.1
Host: www.exemple.cat
Cookie: session_id=abc123
```

---v

### Atributs de les cookies

| Atribut | Funció |
|---|---|
| Nom i valor | Dada que el lloc desa i recupera |
| `Domain` | Dominis als quals s'aplica |
| `Path` | Rutes del lloc on s'envia |
| `Expires` / `Max-Age` | Data de caducitat o durada màxima |
| `Secure` | Només s'envia per una connexió segura HTTPS |
| `HttpOnly` | No permet llegir la cookie directament des de JavaScript |
| `SameSite` | Limita quan s'envia en peticions entre llocs |

Note:
`HttpOnly` dificulta el robatori directe de la cookie mitjançant JavaScript, però no impedeix que una vulnerabilitat XSS faci accions en nom de l'usuari.

---v

### Exemple de configuració

```http
Set-Cookie: session_id=abc123; Path=/; Max-Age=3600; Secure; HttpOnly; SameSite=Strict
```

* La cookie caduca al cap d'una hora.
* Només s'envia per HTTPS.
* JavaScript no la pot llegir directament.
* `SameSite=Strict` restringeix l'enviament en contextos de navegació entre llocs.

---v

### Cookies i privacitat

* Les cookies poden permetre identificar o seguir l'activitat d'un usuari.
* Cal informar de manera clara sobre les finalitats i les opcions disponibles.
* A la Unió Europea, el consentiment per a cookies no essencials depèn de les normes aplicables de privacitat i comunicacions electròniques.
* Recull només les dades necessàries i limita la conservació.
* Ofereix controls reals per acceptar, rebutjar o gestionar les opcions quan sigui requerit.

Note:
Les cookies estrictament necessàries i les cookies d'analítica o publicitàries no tenen necessàriament el mateix tractament legal.

---

## Alternatives i conceptes relacionats

* `localStorage` i `sessionStorage` emmagatzemen dades al navegador; JavaScript hi pot accedir i no s'envien automàticament amb cada petició HTTP.
* Les cookies pròpies i les de tercers són categories segons l'origen, no alternatives tècniques diferents.
* El **fingerprinting** intenta reconèixer un navegador a partir de característiques del dispositiu; és una tècnica de seguiment, no un sistema d'emmagatzematge alternatiu.

---v

### Altres mecanismes per conservar estat

| Mecanisme | On es desa | Com s'utilitza |
|---|---|---|
| **Sessió al servidor** | Al servidor | El client envia un identificador; sovint es transporta en una cookie. |
| **IndexedDB** | Al navegador | Desa dades estructurades; JavaScript les consulta i no s'envien automàticament. |
| **URL o formulari** | A la URL o als camps del formulari | Es torna a enviar en navegar o trametre; és visible i modificable pel client. |
| **Token en `Authorization`** | Al client o a l'aplicació | S'envia a cada petició d'API; cal HTTPS, caducitat i validació. |

No posis secrets ni dades sensibles a URLs o camps ocults. HTTP no desa l'estat per si mateix: cal decidir on conservar-lo i com identificar cada petició.

---

## Autenticació i control d'accés

1. El client demana un recurs restringit.
2. El servidor respon `401 Unauthorized` i `WWW-Authenticate`.
3. El client envia les credencials mitjançant `Authorization`.
4. El servidor verifica i autoritza o denega l'accés.

* **Autenticació:** determina qui és l'usuari.
* **Autorització:** determina què pot fer.
* **Accounting/auditoria:** registra accions i accés.

No confonguis tancar un directori amb protegir tota l'aplicació.

---v

### Mètodes d'autenticació HTTP

| Mètode | Funcionament | Observació |
|---|---|---|
| **Basic** | Usuari i contrasenya codificats en Base64 | No és xifrat; requerir HTTPS |
| **Digest** | Funció resumida de credencials i dades | Millor que Basic, però preferibles protocols moderns |
| **Bearer / tokens** | El client envia un testimoni | Aplicacions i APIs; exigeix validació i caducitat |
| **OAuth / OIDC** | Delegació i identitat | Usats per inici de sessió i autorització externa |

Configuració Apache: 
* mòduls i policies com `auth_basic`, `authn_file`, `authz_user` i `Require`.

---

## Per què serveixen el Tipus MIME?

HTTP transporta recursos/missatges, però el client també necessita saber **com interpretar-lo**. 

El tipus MIME identifica el format del contingut.

MIME vol dir *Multipurpose Internet Mail Extensions*: el sistema va néixer per al correu electrònic, però els tipus de mitjà també s'utilitzen a HTTP. IANA en manté el registre oficial.

Utilitat:
* El servidor indica el tipus de la resposta amb `Content-Type`.
* El client pot anunciar els formats acceptats amb `Accept`.
* El navegador fa servir aquesta informació per mostrar, processar o descarregar el recurs.

note: 
L'extensió del fitxer, per si sola, no garanteix quin contingut hi ha.
HTTP/1.1, HTTP/2 i HTTP/3 mantenen aquesta semàntica; canvia el transport, no la funció del tipus.

---v

### Exemple de capçaleres MIME

En la petició, `Content-Type` descriu el cos que s'envia i `Accept` indica quin format de resposta prefereix el client.

```http
POST /api/cursos HTTP/1.1
Host: www.exemple.cat
Accept: application/json
Content-Type: application/json

{"curs":"HTTP"}
```

El servidor indica el format real de la resposta amb `Content-Type`:

```http
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{"id":42,"curs":"HTTP"}
```

---v

### Com s'organitzen els tipus MIME?

El format general és **`tipus/subtipus`**. 
| Tipus | Subtipus | Exemple |
|---|---|---|
| `text` | `html` | `text/html` |
| `application` | `json` | `application/json` |
| `image` | `png` | `image/png` |
| `audio` | `mpeg` | `audio/mpeg` |
| `multipart` | `form-data` | `multipart/form-data` |

Els paràmetres venen després del tipus i subtipus, separats amb `;`; per exemple, `text/html; charset=utf-8`. `charset` és un paràmetre, no un subtipus.

Registres i estàndards:

* [Registre oficial de tipus de mitjà d'IANA](https://www.iana.org/assignments/media-types/media-types.xhtml)

---

## Evolució d'HTTP

| Versió | Any aproximat | Canvi destacat |
|---|---:|---|
| [HTTP/0.9](https://developer.mozilla.org/en-US/docs/Web/HTTP/Evolution_of_HTTP#http0.9_%E2%80%93_the_one-line_protocol) | 1991 | Peticions simples per obtenir documents |
| [HTTP/1.0](https://developer.mozilla.org/en-US/docs/Web/HTTP/Evolution_of_HTTP#http1.0_%E2%80%93_building_extensibility) | 1996 | Capçaleres i més mètodes |
| [HTTP/1.1](https://developer.mozilla.org/en-US/docs/Web/HTTP/Evolution_of_HTTP#http1.1_%E2%80%93_the_standardized_protocol) | 1997 | Connexions persistents i millores del protocol |
| [HTTP/2](https://developer.mozilla.org/en-US/docs/Web/HTTP/Evolution_of_HTTP#http2_%E2%80%93_a_protocol_for_greater_performance) | 2015 | Multiplexació i compressió de capçaleres |
| [HTTP/3](https://developer.mozilla.org/en-US/docs/Web/HTTP/Evolution_of_HTTP#http3_-_http_over_quic) | Estàndard RFC el 2022 | Transport sobre QUIC |

Les versions noves milloren el transport i el rendiment mantenint els conceptes bàsics de petició i resposta.

---

## Idees clau

* HTTP defineix l'intercanvi de peticions i respostes entre client i servidor.
* Les capçaleres descriuen la petició i la resposta; el cos és opcional.
* Els codis d'estat resumeixen el resultat de la petició.
* Les cookies poden mantenir estat entre peticions i s'han de configurar amb criteris de seguretat i privacitat.
* HTTP evoluciona: HTTP/2 i HTTP/3 canvien el transport, no el model bàsic.

---

## Referències

* [MDN Web Docs: HTTP](https://developer.mozilla.org/docs/Web/HTTP)
* [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
* [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)

---

# Gràcies!

**Preguntes i debat**

* Per què HTTP es considera sense estat?
* Quina diferència hi ha entre una capçalera i el cos del missatge?
* Quins atributs afegiries a una cookie de sessió i per què?

