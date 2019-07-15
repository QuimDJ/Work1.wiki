# Treball1: FutStd-2018-2019

## “Dades i estadístiques dels equips de futbol de 1ª divisió”

Practica1:    _Webscraping_- LLiga de Futbol 1ª Divisió - Temporada 2018-2019<br>
Publicat sota llicència [CC BY-NC-ND 4.0 License](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.ca)<br>
![](https://github.com/QuimDJ/Practica1/blob/master/base_portada/lic.png)
***
_Autors: Juanjo Díez Moya_ / _Quim de Dalmases Juanet_
***
![](https://github.com/QuimDJ/Practica1/blob/master/base_portada/w3scraping.gif)

## [Fitxers font en python](https://github.com/QuimDJ/Practica1) https://github.com/QuimDJ/Practica1

### WebScraping1.py
<p>
Obté les plantilles de la lliga de Primera Divisió del Futbol Espanyol - Temporada 2018-2019.
Les dades obtingudes queden emmatgazemades en dos fitxers segons el tipus de continguts:
<ol>
<b><li> Jugadors.csv</li></b>
</ol>
<p>
  Conté les dades alfanumèriques:
 <ul>
  <li>'idDB':  codi assignat al jugador en la base de dades.</li>
  <li>'Nom':  nom del jugador.</li>
  <li>'Equip':  equip en el que juga.</li>
  <li>'Funcio':  funció al camp, posició de joc.</li>
  <li>'Dorsal':  número que porta a la samarreta.</li>
 </ul>
</p>
<ol start=2> 
<b><li> fotos.pickle</li></b>
</ol>
<p>
    Conté en format binari les fotografies de tots els 595 jugadors inscrits. En el cas de no disposar de fotografia se li assigna una   imatge per defecte de color fosc, i per cada fotografia les dades alfanumèriques identificatives en format:
  nomEquip_dorsal_nomJugador
</p>
</ul>
</p>

### WebScraping2.py
<p>
Obté les dades de les estadístiques dels 100 millors jugadors de la lliga.
<ol>

  <li> Estadístiques_jugadors.csv </li>

<p>
Els atributs inclosos en les estadístiques son:

                              'jug_id':  id assignat en la base de dades.                 Ex: '01_0101_2018_19054'
                                 'nom':  nom i cognoms del jugador.                       Ex: 'Messi'       
                            'nomEquip':  nom de l'equip on juga.                          Ex: 'Barcelona'
                             'posicio':  posició en el camp.                              Ex: 'Delantero'
                                'gols':  nº de gols marcats.                              Ex: 31
                        'ranking_gols':  posició en ranking de gols marcats.              Ex: 1
                         'promig_gols':  promig de gols marcats.                          Ex: 1.15
                             'partits':  nº de partits jugats.                            Ex: 27
                            'targetes':  nº de targetes que li han mostrat.               Ex: 2
                    'ranking_targetes':  posició en el ranking de targetes.               Ex: 240
                    'targetes_grogues':  nº de targetes grogues rebudes.                  Ex: 2
          'ranking_targetes_vermelles':  posició en el ranking                            Ex: 233
                                         de targetes vermelles.                           
                        'assistencies':  nº d'assistències realitzades.                   Ex: 12
                'ranking_assistencies':  posició en el ranking de assistències.           Ex: 1
                 'promig_assistencies':  promig d'assistències.                           Ex: 0.44
                              'passes':  nº de passes.                                    Ex: 1532
                         'passes_bons':  nº de passes bons.                               Ex: 1258
                 'ranking_passes_bons':  posició en el ranking de passes bons.            Ex: 15
                  'promig_passes_bons':  promig de passes bons.                           Ex: 82.11
                      'ranking_passes':  posició en el ranking de                         Ex: 12
                             'gols_ok':  nº de gols comptabilitzats en la base de dades.  Ex: 20
                     'ranking_gols_ok':  posició en el ranking de gols ok.                Ex: 170
                      'promig_gols_ok':  promig de gols ok.                               Ex: 0.74
  
</p>
</ol>
</p>

### WebScraping3.py
<p>
Processament en paral·lel de l'adquisició de la següent informació:
<ol>
<li>Trofeu Pichichi</li>
<li>Trofeu Zamora</li>
<li>Trofeu Miguel Muñoz</li>
</p><br>
<p>
El resultat del webscraping, queda organitzat en tres fitxers:
<ul>
<li><b>pichichi_stats.csv</b></li>
<li><b>zamora_stats.csv</b></li>
<li><b>miguel-munoz_stats.csv/b></li>
</ul>
</p>

## Utilitats complementàries

### Visualitza_Jugadors.py

<p>
  Utilitza la funció 'jugadors_equips' per llegir el fitxer 'Fotos.pickle' que conté, en format binari, les imatges de cada jugador.
  Ex:
        jugadors_equips(['Betis','Eibar'])  
 <ol>
  <li>Carregaria totes les imatges en un diccionari.</li>
  <li>Mostraria les imatges dels jugadors del Betis i de l'Eibar.</li>
  <li>Si li passem una llista buida ([]), crea el diccionari i no mostra res en la sortida de l'intèrpret de python.</li>
  <li>Si li passem la següent llista imprimiria totes les fotografies dels jugadors de la lliga.</li>
  <br>
  <p>
   llista_equips=['Alavés','Athletic','Atlético','Barça','Betis','Celta','Eibar','Espanyol',
               'Getafe','Girona','Huesca','Leganés','Levante','Rayo','Real Madrid','Real Sociedad',
               'Sevilla FC','Valencia','Valladolid','Villarreal']
  </p>
  </ol>
</p>

### Llegir_CSV.py
<p>
  Exemple d'ús de com carregar les dades resultants del webscraping en dues variables de Python, per iniciar els processos d'anàlisi.</p>






# Treball2: Red Wine Quality
Estudi de la influencia de les característiques físic-químiques de les mostres de vi blanc i negre amb la qualitat atorgada.

Publicat sota llicència [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.ca.html)  
![License CC-BY-NC-ND](https://www.gnu.org/graphics/gplv3-127x51.png)
***
Autors: Quim de Dalmases Juanet / Juanjo Díez Moya

**Contribucions**

| Contribucions             | Firma                 |
| ------------------------- | --------------------- |
| Investigació prèvia       | quimdalmases i jdiezm |
| Redacció de les respostes | quimdalmases i jdiezm |
| Desenvolupament de codi   | quimdalmases i jdiezm |

***

![Red Wine](https://i.imgur.com/Iwi7vYH.png)

Fitxers font en python https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi

## Fitxers que integren la pràctica:

- Prac2_quimdalmases_jdiezm.rmd es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/blob/master/Prac2_quimdalmases_jdiezm.Rmd)
- Prac2_quimdalmases_jdiezm.pdf es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/Prac2_quimdalmases_jdiezm.pdf)

## Fonts de dades:

- wineQualityInfo.txt es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/wineQualityInfo.txt)
- winequality-red.csv es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/winequality-red.csv)
- winequality-white.csv es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/winequality-white.csv)
- winequality.names es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/winequality.names)

## Dataset final:

- dataset_final.csv es pot descarregar [aquí](https://github.com/QuimDJ/Practica2/tree/Practica2_RedWine_Cleaning_Analisi/dataset_final.csv)




