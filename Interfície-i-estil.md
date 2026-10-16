# Guia de Disseny, Interfície i Mapa: PROCICOORD

Aquesta pàgina de la Wiki detalla l'estructura visual, el funcionament de la interfície d'usuari (UI), el sistema de cartografia i l'estil estètic del simulador de gestió d'emergències PROCICOORD (Centre de coordinació d'emergències).

## 1. Estil Visual i Disseny (UI/UX)

El disseny visual del joc està inspirat en els sistemes moderns de coordinació d'emergències realistes (com les sales de comandament del CECOPI / 112).

* **Tema Fosc (Dark Mode):** S'utilitza una paleta de colors foscos (`#12181F`, `#1A232E`) per al fons i la barra superior, millorant el contrast visual, reduint la fatiga visual i destacant les alertes crítiques.

* **Tipografia:** Neta, d'estil sans-serif, dissenyada per a una lectura ràpida de dades, hores i tipus d'incidència.

* **Codi de Colors de Gravetat:**

  * **Crítica / Vermell:** Emergència greu que requereix atenció immediata (ex. Inundació urbana).

  * **Important / Taronja:** Incidència d'abast mitjà (ex. Accident químic).

  * **Seguiment / Groc:** Situació en monitoratge o d'alerta inicial (ex. Accident de trànsit greu).

  * **Informació de Radar:** Graus de precipitació des de feble (blau) fins a tempesta (lila/roig).

## 2. Estructura de la Interfície

La pantalla es divideix principalment en tres zones operatives:

### 1. Barra Superior (Header / Panel de Control)

Ubicada a la part superior de la pantalla, conté la informació del sistema i els controls del temps simulat:

* **Identificador de l'aplicació:** Logotip i nom `PROCICOORD - Centre de coordinació d'emergències`.

* **Estat del Sistema:** Indicador d'estat (ex. `SISTEMA OPERATIU`).

* **Controls de Simulació:**

  * Botó de REPRENDRE / PAUSA.

  * Selector de velocitat del temps (`1x`, `5x`, `10x`).

* **Usuari i Rol:** Identificador de l'operador actiu (ex. `OP - Operador de torn`).

* **Rellotge del Simulador:** Mostra el dia de la setmana i l'hora exacta simulada (ex. `DISSABTE, 00:11`).

### 2. Panel Lateral Esquerre (Sala de Coordinació)

És el menú interactiu de llista d'incidències actives:

* **Comptador d'emergències:** Badge vermell que indica el nombre total d'emergències actives (ex. `6`).

* **Cercador integrat:** Camp de text per filtrar emergències per tipus o municipi.

* **Filtre / Ordre:** Desplegable per ordenar la llista (ex. *Més greu a menys greu*).

* **Targetes d'Incidència (Cards):** Cada targeta mostra:

  * Tipus d'incidència (ex. *Inundació urbana*, *Accident químic*, *Accident de trànsit greu*).

  * Ubicació / Municipi (ex. *Vilallonga de Ter*, *Llanars*, *Barcelona*, *Capçanes*).

  * Nivell de gravetat (CRÍTICA, IMPORTANT, SEGUIMENT).

  * Estat actual (ex. *En intervenció*, *Detectat*).

  * Hora de registre.

## 3. El Mapa i Capes Cartogràfiques

El mapa és l'element central de la simulació. Està basat en cartografia real (tiles OpenStreetMap / IGN) adaptada per a l'àmbit territorial de Catalunya i zones adjacents.

### Marcadors i Elements del Mapa

* **Pin d'Incidència:** Marcadors d'emergència amb icones d'alerta acolorits segons la severitat (Vermell, Taronja, Groc).

* **Capa de Radar Meteorològic (Simulació):** Visualització de cèl·lules de pluja i tempestes mitjançant capes de calor (heatmaps) de colors de verd a vermell/lila.

### Eines i Superposicions del Mapa

1. **Línia del Temps / Control Temporal del Mapa (Part superior esquerra del mapa):**

   * Permet navegar entre la predicció o estat actual i el futur immediat (`Ara`, `+1 h`, `+2 h`, `+3 h`) i botó de `Reproduir`.

2. **Controls de Zoom (`+` / `-`):** Situats a la cantonada superior esquerra per apropar-se o allunyar-se de la zona d'emergència.

3. **Selector de Capes (Capes - Superior dreta):**

   * Permet activar o desactivar superposicions com:

     * Evacuacions i confinaments

     * ES-Alert per comarques (Avisos a la població)

     * Radar meteorològic

4. **Llegenda del Mapa (Flotant a la part inferior esquerra):**

   * Desglossament visual explicatiu de tots els símbols, nivells d'incidència, intensitat del radar i alertes a la població (Groc, Taronja, Vermell).
