# Plans d'estudis soportats

Per consultar les assignatures de cada pla d'estudis es fan servir uns codis que identifiquen el
pla d'estudis en qüestió. El Gnank només soporta els plans d'estudis pels quals hi hagi un codi
disponible.

De la [API del Racó](https://raco.fib.upc.edu/oauth/gestio-api/api.jsp):

> **URL: `/api/horaris/assignatures-titulacio.txt`**

> Retorna les sigles de les assignatures d'una titulació que tenen horari. Els possibles codis son `GRAU`, `MAI`, `MEI`, `MIRI`, `DKDM`, `IT4BI` i els màster i enginyeries a extingir (`EI03`, `ETG03`, `ETS03`, `MC06`, `MC09`, `MIA06`, `MIA09`, `MTI06`, `MTI09`).

> Exemple: https://raco.fib.upc.edu/api/horaris/assignatures-titulacio.txt?codi=GRAU


### Relació de codis i pla d'estudis

|  Codi   | Pla d'estudis                                                             |
|---------|---------------------------------------------------------------------------|
| `GRAU`  | Grau en Enginyeria Informàtica                                            |
| `MEI`   | Màster en Enginyeria Informàtica                                          |
| `MAI`   | Master in Artificial Intelligence                                         |
| `MIRI`  | Master in Innovation and Research in Informatics                          |
| `IT4BI` | Erasmus Mundus Master in Information Technology for Business Intelligence |
| **En procés d'extinció**                                                            |
| `EI03`  | Enginyeria Informàtica Superior (pla 2003)                                |
| `ETG03` | Enginyeria Tècnica de Gestió (pla 2003)                                   |
| `ETS03` | Enginyeria Tècnica de Sistemes (pla 2003)                                 |

En cas que hi hagi un nou màster / pla d'estudis que no estigui incorporat al Gnank, feu-m'ho saber
afegint un ticket a l'apartat [**Issues**](https://github.com/mcornella/gnank/issues) — o també el podeu afegir vosaltres mateixos a la variable `CARRERES` de l'arxiu [`src/dades.py`](https://github.com/mcornella/gnank/blob/master/src/dades.py#L23).

La informació actualitzada dels màsters impartits es pot trobar a [Màsters – Facultat d'Informàtica de Barcelona](http://www.fib.upc.edu/fib/masters.html).
