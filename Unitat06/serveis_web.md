# Unitat 6: Serveis web

**Mòdul:** Serveis de Xarxa i Internet  
**Cicle:** Administració de Sistemes Informàtics en Xarxa

Note:
Presentació basada en els continguts de la unitat i els apunts Apunts_ServeiWebv2.pdf.

---

## Objectius

En acabar, hauràs de poder:

* Explicar el funcionament del servei web i del protocol HTTP.
* Diferenciar URI, URL, pàgina, lloc i aplicació web.
* Identificar servidors, navegadors i proxies.
* Interpretar missatges, capçaleres i codis HTTP.
* Configurar mòduls i allotjament virtual.
* Aplicar autenticació, HTTPS, registre i monitorització.

---

## De què parlem </br>quan diem «web»?

* **HTTP** és el protocol d'aplicació que permet accedir a recursos hipermèdia remots.
* **WWW** és el sistema de recursos distribuïts connectats mitjançant hiperenllaços.
* Es basa principalment en el model **client–servidor** sobre TCP/IP.
* El **W3C** coordina estàndards com HTML, XHTML, CSS i XML.
* Els estàndards permeten interoperabilitat, també si els navegadors tenen implementacions diferents.

Note:
La Web i Internet no són sinònims: Internet és la xarxa i la Web és un dels seus serveis.

---

## Components del servei web

```mermaid
flowchart LR
    U[Usuari] --> C[Client web / navegador]
    C -->|Petició HTTP| P[Proxy opcional]
    P -->|Petició HTTP| S[Servidor web]
    S -->|Recurs| P
    P -->|Resposta HTTP| C
    S --> D[Fitxers / bases de dades / aplicacions]
```

* Recursos
* Noms i adreces (URI i URL)
* Clients web
* Servidors web
* Proxies
* Protocol HTTP
* Tecnologies web

note: corregir lletre o tipus de lletre de flowchart LR

---

## Recursos

</br>

`Exemples?`

---v

### Pàgina, lloc i aplicació web

| Concepte | Descripció | Exemple |
|---|---|---|
| **Pàgina web** | Document o conjunt d'informació hipermèdia | Article, formulari, catàleg |
| **Lloc web** | Pàgines relacionades sota un domini | `exemple.cat` |
| **Aplicació web** | Lloc o programa amb què l'usuari interactua | Tenda, intranet, aula virtual |

</br>

* Una pàgina pot ser estàtica o dinàmica.
* El contingut dinàmic es genera o transforma mitjançant aplicacions i dades.
* HTML estructura, CSS presenta i JavaScript afegeix comportament al navegador.

---

## URI i URL

* Una **URI** (***Uniform Resource Identifier***) 
  
  És una cadena que identifica de manera uniforme un recurs: una pàgina, una imatge, un servei o un altre objecte.
* Una **URL** (***Uniform Resource Locator***) 
  
  És una URI que indica **com localitzar i accedir** al recurs mitjançant un esquema i una ubicació.

---v

### Exemple URL
* Una URL habitual està formada per esquema, autoritat i ruta:

```text
https://www.exemple.cat/curs/index.html
└─┬─┘  └───────┬────────┘ └─────┬──────┘
 esquema      autoritat           ruta
```

* **Esquema:** `https` indica el protocol i el sistema d'accés.
* **Autoritat:** `www.exemple.cat` indica el servidor o domini.
* **Ruta:** `/curs/index.html` identifica el recurs dins del servidor.
* Altres exemples: `ftp://`, `mailto:`, `file:` o `ws://`.
* Exemple de URI que no és una URL: `urn:isbn:9780123456786` identifica un llibre, però no indica per sí sola com accedir-hi.

Note:
En l'ús quotidià «URI» i «URL» sovint s'utilitzen com a termes pràcticament intercambiables.

---

## El servidor web

* Recepciona peticions HTTP i envia recursos o respostes d'error.
* Pot servir fitxers estàtics i executar o delegar aplicacions dinàmiques.
* Pot accedir a recursos locals o a altres serveis de xarxa.
* Normalment escolta HTTP al port **80/TCP** i HTTPS al port **443/TCP**.
* Sol disposar d'una arquitectura modular.

`Exemples servidors?`

note: Apache HTTP Server, Nginx, IIS, Lighttpd i Caddy.

---

## Clients i navegadors web

* Són programes que accedeixen a recursos mitjançant URIs utilitzant el protocol HTTP.
* Reben, interpreten i presenten els recursos.
* Si no poden gestionar un recurs, poden obrir una aplicació externa.
* Gestionen memòria cau, cookies, historial i contrasenyes.
* Ofereixen configuració de llengua, privacitat, seguretat i extensions.

`Exemples navagadors?`

Note:
Exemples: Firefox, Chrome, Edge, Safari i navegadors en mode text.
La compatibilitat no depèn només del navegador: també depèn de les tecnologies i opcions servides per l'aplicació web.

---v

### Aparença i nivell de seguretat del navegador

* Opcions d'aparença: tema, zoom, tipus de lletra i idiomes.
* Gestió de cookies i permisos per lloc.
* Bloqueig de finestres emergents i contingut perillós.
* Advertències de certificats i connexions no segures.
* Actualitzacions automàtiques i extensions verificades.
* Proteccions contra seguiment, phishing i descàrregues malicioses.

Un navegador segur és important, però no substitueix un servidor, una aplicació i una xarxa ben configurats.

---

## Proxies web

* **Proxy directe:**

  Intermediari a la xarxa del client.
</br>

* **Proxy invers:** 

  ntermediari a la xarxa del servidor.

---v

### Proxy directe


A la xarxa del client:

``` mermaid
flowchart LR
    subgraph Xarxa_client["Xarxa del client"]
        A[Client] --> B[Proxy]
    end

    B --> I

    I@{ shape: cloud, label: "Internet" }

    I --> S1[Servidor extern 1]
    I --> S2[Servidor extern 2] 
    I --> S3[Servidor extern 3]
```

* controla
* registra
* emmagatzema
* censura
* ...

---v

### Proxy invers

A la xarxa del servidor:
```mermaid
flowchart LR

    I@{ shape: cloud, label: "Internet" }
    D[Client] --> I
    
    I --> E

    E[Proxy invers]
    subgraph Xarxa_servidor["Xarxa del servidor"]
        E --> F[Servidor web 1]
        E --> G[Servidor web 2]
    end
```
* permet filtre
* memòria cau
* balanceig de carrega
* securització TLS
* ... 

---

## Decisions de disseny

Abans d'implementar un servei, respon:

* Quin contingut serà estàtic o dinàmic?
* Quin servidor i arquitectura necessitem?
* Quants llocs virtuals i IPs es comparteixen?
* Qui autenticarà i autoritzarà els usuaris?
* Quin certificat i quin domini protegeix?
* Quins logs, mètriques i alertes conservaràs?
* Com provees rendiment, còpies i recuperació?

La configuració ha de ser reproduïble i documentada.

---

## Idees clau

* La Web és un servei distribuït basat en HTTP i el model client–servidor.
* URLs, MIME i HTTP formen el llenguatge de peticions i recursos.
* Els clients, servidors i proxies tenen rols diferents i interactuen mitjançant capçaleres i estats.
* Els virtual hosts permeten allotjar diversos llocs en la mateixa infraestructura.
* HTTPS combina TLS, certificats i HTTP segur.
* Autenticació, aplicació segura, logs i monitorització són essencials.

---

## Referències

* [W3C](https://www.w3.org/)
* [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
* [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [MDN: HTTP](https://developer.mozilla.org/docs/Web/HTTP)
* [IANA Media Types](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)

---

# Gràcies!

**Preguntes i debat**

* Per què HTTP sense TLS no és segur?
* Quina diferència hi ha entre autenticació i autorització?
* Quines dades necessitem per triar virtual hosting basat en nom o en IP?

---
