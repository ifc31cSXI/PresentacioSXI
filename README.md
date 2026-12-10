# PresentacioSXI


note:
Per poder veure les presentacions des del VS:
(ctrl+shift+p) Live Server: Open with Live Server 
Despres per exemple copia la URL:
http://localhost:5500/index-slide.html?md=Unitat04/serveis_dns.md


## Veure notes del presentador
Pitja S

Canvi diapositiva horitzontal

---

Canvi diapositiva vertical

---v

Enllaçar amb imatge o enllaç
![resposta](img/missatge_resposta.png)

Per incloure imatges de grandària diferent de la per defecte

<img src="img/exemple.png" alt="Descripció"
     style="width: 60%; height: auto; margin: 0.35em 1rem 0 1.6rem;">

1. item1
2. item2

* punt1
* punt2

Exemple codi
```bash
echo "hola" > file.txt
cat file.txt
```

Exemple fluxes 

<!-- .slide: class="mermaid-left" -->
```mermaid
sequenceDiagram
    participant C as Client / navegador
    participant S as Servidor web
    C->>S: Petició HTTP (request)
```

Bloc de text destacat.
> hola

text `destacat`,  text **negrete**, text *cursiva* ...