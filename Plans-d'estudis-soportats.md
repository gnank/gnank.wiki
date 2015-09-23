# Plans d'estudis soportats

Per consultar les assignatures de cada pla d'estudis es fan servir uns codis que identifiquen el
pla d'estudis en qüestió. El Gnank només soporta els plans d'estudis pels quals hi hagi un codi
disponible.

De la [API del Racó](https://raco.fib.upc.edu/oauth/gestio-api/api.jsp):

> **URL: `/api/horaris/assignatures-titulacio.txt`**

> Retorna les sigles de les assignatures d'una titulació que tenen horari. Els possibles codis son `GRAU`, `MAI`, `MEI`, `MIRI`, `DKDM`, `IT4BI` i els màster i enginyeries a extingir (`EI03`, `ETG03`, `ETS03`, `MC06`, `MC09`, `MIA06`, `MIA09`, `MTI06`, `MTI09`).

> Exemple: https://raco.fib.upc.edu/api/horaris/assignatures-titulacio.txt?codi=GRAU


### Relació de codis i pla d'estudis

|  Codi   | Pla d'estudis                                              |
|---------|------------------------------------------------------------|
| `GRAU`  | Grau                                                       |
| `MEI`   | Master en Enginyeria Informàtica                           |
| `MAI`   | Master in Artificial Intelligence                          |
| `MIRI`  | Master in Innovation and Research in Informatics           |
| `DKDM`  | Master in Data Mining and Knowledge Management             |
| `IT4BI` | Master in Information Technology for Business Intelligence |
| **En procés d'extinció**                                             |
| `EI03`  | Enginyeria Informàtica Superior (pla 2003)                 |
| `ETS03` | Enginyeria Tècnica de Sistemes (pla 2003)                  |
| `ETG03` | Enginyeria Tècnica de Gestió (pla 2003)                    |
| `MC06`  | Màster en Computació (pla 2006)                            |
| `MC09`  | Màster en Computació (pla 2009)                            |
| `MIA06` | Màster en Intel·ligència Artifical (pla 2006)              |
| `MIA09` | Màster en Intel·ligència Artifical (pla 2009)              |
| `MTI06` | Màster en Tecnologies de la Informació (pla 2006)          |
| `MTI09` | Màster en Tecnologies de la Informació (pla 2009)          |

En cas que hi hagi un nou màster / pla d'estudis que no estigui incorporat al Gnank, feu-m'ho saber
afegint un ticket a l'apartat [**Issues**](https://github.com/mcornella/gnank/issues) — o també el podeu afegir vosaltres mateixos a la variable `CARRERES` de l'arxiu [`src/dades.py`](https://github.com/mcornella/gnank/blob/master/src/dades.py#L23).

La informació actualitzada dels màsters impartits es pot trobar a [Màsters – Facultat d'Informàtica de Barcelona](http://www.fib.upc.edu/fib/masters.html).
