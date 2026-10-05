
01-RA1-GestorsContinguts/A2-Conceptes/conceptes-web.md

---
tags: [MP08, RA1, A2, conceptes, web, CMS]
created: 10/5/2026
status: completat
---

# A2 -- Conceptes Bàsics Web i CMS

## Tasca 1 · Conceptes clau

> [!INFO] Enunciat
> Defineix amb les teves pròpies paraules (no copiades) els sis conceptes
> següents: URL, HTTP/HTTPS, servidor web, CMS, base de dades i
> client-servidor. Cada definició ha d'anar acompanyada d'un exemple real.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): tots els conceptes definits amb paraules pròpies,
>   amb exemples i citats correctament.
> - Suficient (5-8): conceptes presents però parcialment copiats o sense
>   exemples.
> - Insuficient (0-4): nota absent, buida o copiada íntegrament.

> [!NOTE] Definicions clau
> - **URL**: Es la adreça de qualsevol contingut de una web i indica on es troba un recurs i com accedir a ell. Exemple: https://www.google.com/
> - **HTTP/HTTPS**: HTTP es un llenguatge de port 80 que viatga en text pla i pot llegir-ho tot i a de mes no esta protegida a diferencia de HTTPS. HTPPS es de port 443 i el seu candau indica que esta protegit.  Exemple: https://www.google.com/ i http://neverssl.com. 
> - **Servidor web**: Un servidor web es un programari que escolta peticions HTTP i respon amb fitxers o pagines generades. Exemple: Apache i Ngix 
> - **CMS**: Es un programari que permet crear i gestionar una web dinamica des d'un panell. Exemple: Wordpress
> - **Base de dades**: Una base de dades es informacio organitzada en taules que es consulta amb SQL. Exemple: https://www.amazon.es/
> - **Client-servidor**: És un disseny de programa on un dispositiu sol·licita recursos o serveis a un altre programa especialitzat procés i resposta. Exemple: P2P

## Tasca 2 · Mapa mental de l'arquitectura CMS

> [!INFO] Enunciat
> Crea un mapa mental de l'arquitectura d'un CMS fent servir llistes
> imbricades de Markdown. Ha de tenir les quatre capes (presentació,
> lògica, dades, infraestructura), cadascuna amb els seus elements.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): mapa complet amb les quatre capes.
> - Suficient (5-8): mapa present però incomplet (falten capes).
> - Insuficient (0-4): sense mapa mental o incorrecte.

- CMS (ex: WordPress)
  - Capa de presentació
    - Plantilles i temes
    - HTML, CSS i JavaScript
    - Interfície d’administració
    - Formularis i navegació
  - Capa lògica
    - Gestió d’usuaris i permisos
    - Gestió de continguts
    - Plugins i extensions
    - API i regles de negoci
  - Capa de dades
    - Base de dades
    - Taules de continguts i usuaris
    - Fitxers multimèdia
    - Sistema de memòria cau
    - Còpies de seguretat
  - Infraestructura
    - Servidor web (Apache o Nginx)
    - Servidor d’aplicacions / PHP
    - Sistema operatiu
    - Xarxa i domini
    - Emmagatzematge
    - Seguretat i monitoratge

## Mapa Mental -- Arquitectura d'un CMS

- CMS (ex: WordPress)
  - Capa de presentació
    - [element 1]
    - [element 2]
  - Capa lògica
    - [element 1]
    - [element 2]
  - Capa de dades
    - [element 1]
    - [element 2]
  - Infraestructura
    - [element 1]
    - [element 2]

## Tasca 3 · Taula comparativa amb IA

> [!INFO] Enunciat
> Usa una eina d'IA amb el prompt indicat a sota, exactament com està
> escrit. Enganxa la resposta i afegeix una reflexió sobre què n'has
> revisat o canviat.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): prompt complet + taula generada + reflexió
>   crítica sobre la resposta.
> - Suficient (5-8): prompt present però sense reflexió crítica.
> - Insuficient (0-4): sense ús de IA o sense documentació.

> [!QUOTE] Prompt utilitzat
> «Actua com a professor de Formació Professional d'Informàtica. Estic
> cursant el mòdul MP08 (Aplicacions Web) del cicle SMX. Necessito una
> taula comparativa entre web estàtica i web dinàmica amb les columnes:
> Característica, Web Estàtica, Web Dinàmica. Afegeix exemples reals de
> cada tipus. Respon en català i en format Markdown.»

## Taula Comparativa (generada amb IA -- revisada per mi)

**Taula comparativa: Web estàtica vs Web dinàmica**  
*(Mòdul MP08 – Aplicacions Web | Cicle SMX)*

| Característica              | Web Estàtica                                      | Web Dinàmica                                              |
|-----------------------------|---------------------------------------------------|-----------------------------------------------------------|
| **Contingut**               | Fix, predefinit. No canvia tret que es modifiqui el fitxer HTML/CSS/JS. | Generat o modificat en temps real segons l’usuari, dades o interaccions. |
| **Tecnologia principal**    | HTML, CSS i JavaScript (client-side).             | HTML + CSS + JS + llenguatges de servidor (PHP, Python, Node.js, ASP.NET…) + bases de dades. |
| **Processament**            | Es fa només al navegador de l’usuari (client).    | Es fa al servidor i/o al client (AJAX, frameworks).       |
| **Interactivitat**          | Limitada (animacions, menús, validacions bàsiques). | Alta: formularis, login, cerca, carros de compra, actualitzacions en viu… |
| **Actualització de contingut** | Manual: cal editar i pujar els fitxers.          | Automàtica o mitjançant panells d’administració (CMS).    |
| **Base de dades**           | No necessària.                                    | Habitualment sí (MySQL, PostgreSQL, MongoDB…).            |
| **Velocitat de càrrega**    | Molt ràpida (fitxers estàtics).                   | Depèn del servidor, consultes a BD i optimització.        |
| **Seguretat**               | Més senzilla (menys punts d’atac).                | Més complexa (SQL injection, XSS, autenticació…).         |
| **Cost de manteniment**     | Baix.                                             | Més alt (servidor, BD, actualitzacions de codi).          |
| **Escalabilitat**           | Fàcil amb CDN.                                    | Requereix arquitectura de servidor i optimització.        |
| **SEO**                     | Excel·lent (contingut fix i indexable).           | Bona si s’optimitza (SSR, prerendering…), però més delicada. |
| **Exemples reals**          | - Pàgina personal o portafoli simple<br>- Documentació tècnica (MDN, docs de llibreries)<br>- Llocs corporatius antics sense formulari<br>- Landing pages estàtiques de productes | - Botigues online (Amazon, PCComponentes)<br>- Xarxes socials (Instagram, X/Twitter)<br>- CMS com WordPress, Moodle<br>- Aplicacions bancàries o de reserves (Renfe, Booking)<br>- Panells d’administració i dashboards |

> [!TIP] Reflexió IA
> He revisat que tot estuiges corregit ben fet, que no es inventi les coses i mes

## Tasca 4 · Diari d'aprenentatge

> [!INFO] Enunciat
> Omple l'entrada d'avui al diari d'aprenentatge amb dues o tres frases
> sobre què has après i què t'ha costat més. Es guarda en una nota
> independent: `06-Diari-Aprenentatge/[ANY-MES-DIA].md`.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): diari omplert amb reflexió sobre l'aprenentatge
>   del dia.
> - Suficient (5-8): diari present però superficial.
> - Insuficient (0-4): sense entrada al diari.
