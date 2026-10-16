## Introducció


El projecte utilitza tecnologies web estàndard i, en la seva estructura actual, està organitzat al voltant de tres fitxers principals:

- `index.html`: estructura de la interfície.
- `styles.css`: disseny i presentació visual.
- `app.js`: lògica i comportament de l'aplicació.

Aquesta separació permet mantenir el projecte senzill, facilitar-ne el desenvolupament i preparar-lo per incorporar noves funcionalitats.

## Estructura de directoris

```text
PROCICOORD/
├── public/
│   ├── favicon.png
│   ├── logo.png
│   ├── manifest.webmanifest
│   └── og-image.png
├── LICENSE
├── README.md
├── admin-status.txt
├── app.js
├── idea.md
├── index.html
└── styles.css
```

### Directori `public/`

Conté els recursos estàtics del projecte que s'utilitzen a la interfície o en la configuració de la web.

| Fitxer | Funció |
|---|---|
| `favicon.png` | Icona que identifica PROCICOORD a la pestanya del navegador. |
| `logo.png` | Logotip del projecte, utilitzable a la interfície i en altres materials. |
| `manifest.webmanifest` | Metadades de l'aplicació web, especialment per a la seva possible instal·lació com a PWA. |
| `og-image.png` | Imatge de previsualització que es pot mostrar quan es comparteix un enllaç a les xarxes socials o altres plataformes compatibles. |

### Fitxers de l'arrel

| Fitxer | Funció |
|---|---|
| `index.html` | Defineix l'estructura HTML de la pàgina i els punts d'entrada dels estils i scripts. |
| `styles.css` | Conté els estils visuals, la distribució dels elements i les regles de presentació responsiva. |
| `app.js` | Conté la lògica JavaScript de l'aplicació i les interaccions de la interfície. |
| `README.md` | Presenta el projecte, les seves característiques i les instruccions bàsiques per executar-lo o contribuir-hi. |
| `idea.md` | Document de referència amb la visió general del joc, les mecàniques previstes i els requisits funcionals. |
| `LICENSE` | Defineix els termes legals de llicència i ús del codi. |
| `admin-status.txt` | Fitxer de text relacionat amb l'estat administratiu del projecte. La seva funció concreta depèn de la implementació actual. |

## Arquitectura de l'aplicació

### Capa d'estructura: HTML

**Fitxer:** `index.html`

És el punt d'entrada de la interfície web. Defineix els elements HTML que formen la pantalla principal i incorpora els fitxers CSS i JavaScript necessaris.

Les seves responsabilitats són:

- Definir l'estructura general de la interfície.
- Organitzar les zones principals de la pantalla.
- Proporcionar els elements que JavaScript necessita per interactuar amb la interfície.
- Carregar els estils i la lògica de l'aplicació.

L'HTML hauria de contenir principalment estructura i contingut, evitant concentrar-hi la lògica de simulació.

### Capa visual: CSS

**Fitxer:** `styles.css`

Gestiona l'aparença de PROCICOORD i l'organització visual de les diferents zones de la interfície.

Les seves responsabilitats són:

- Definir la paleta de colors i la identitat visual.
- Distribuir el mapa, els panells i les eines de gestió.
- Estilitzar les incidències segons el seu tipus, estat o gravetat.
- Adaptar la interfície a diferents mides de pantalla.
- Aplicar animacions i transicions quan siguin útils.

L'estil visual està orientat a transmetre la sensació d'un centre professional de coordinació d'emergències, prioritzant la llegibilitat i l'accés ràpid a la informació.

### Capa de lògica: JavaScript

**Fitxer:** `app.js`

És el punt central del comportament interactiu de l'aplicació.

Segons les funcionalitats implementades, aquesta capa pot encarregar-se de:

- Gestionar les interaccions de l'usuari.
- Actualitzar els elements de la interfície.
- Gestionar l'estat de la simulació.
- Processar les incidències i les comunicacions.
- Controlar el temps del torn.
- Coordinar les accions del jugador amb els canvis de la simulació.

A mesura que augmenti la complexitat, convé separar les responsabilitats internes del JavaScript en mòduls independents, en lloc de concentrar tota la lògica en un únic fitxer.

## Flux de funcionament

A grans trets, el funcionament de l'aplicació segueix aquest esquema:

```text
Usuari
  │
  ▼
index.html
  │
  ├── styles.css
  │     └── Presentació visual
  │
  └── app.js
        │
        ├── Gestió de la interfície
        ├── Estat de la simulació
        ├── Gestió d'incidències
        ├── Comunicacions
        └── Actualització de la pantalla
```

L'usuari interactua amb la interfície, JavaScript processa les accions i els canvis necessaris es reflecteixen a la pantalla.

Aquest esquema representa una visió conceptual de l'arquitectura. La distribució interna exacta de les responsabilitats depèn del codi implementat a `app.js`.

## Documentació relacionada

- `README.md`: presentació general i instruccions del projecte.
- `idea.md`: concepte, mecàniques i requisits funcionals del simulador.
- `LICENSE`: condicions de llicència del projecte.