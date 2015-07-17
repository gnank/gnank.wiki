# Plans d'estudis soportats

Per consultar les assignatures de cada pla d'estudis es fan servir uns codis que identifiquen el
pla d'estudis en qüestió. El Gnank només soporta els plans d'estudis pels quals hi hagi un codi
disponible.

De la [API del Racó](https://raco.fib.upc.edu/oauth/gestio-api/api.jsp):

> **URL: `/api/horaris/assignatures-titulacio.txt`**

> Retorna les sigles de les assignatures d'una titulació que tenen horari. Els possibles codis son: `MTI GRAU EI03 ETG03 ETS03 MC MIA CANS EMDC`.

> Exemple: https://raco.fib.upc.edu/api/horaris/assignatures-titulacio.txt?codi=GRAU


### Relació de codis i pla d'estudis

|  Codi   | Pla d'estudis                                                             |
|---------|---------------------------------------------------------------------------|
| _GRAU_  | Grau en Enginyeria Informàtica                                            |
| _EI03_  | Eng. Informàtica Superior (pla 2003)                                      |
| _ETS03_ | Eng. Tècnica de Sistemes (pla 2003)                                       |
| _ETG03_ | Eng. Tècnica de Gestió (pla 2003)                                         |
| **Màsters**                                                                         |
| _MEI_   | Màster en Enginyeria Informàtica                                          |
| _MAI_   | Master in Artificial Intelligence                                         |
| _MIRI_  | Master in Innovation and Research in Informatics                          |
| _IT4BI_ | Erasmus Mundus Master in Information Technology for Business Intelligence |

**NOTA: la documentació de la API del Racó és obsoleta.** Per exemple, el codi `MEI` no es troba
documentat a la API però funciona per al _Màster en Enginyeria Informàtica_, i els codis `MC`, `MIA`, `CANS` i `EMDC` ja no funcionen perquè els màsters corresponents ja no s'imparteixen.

En cas que hi hagi un nou màster / pla d'estudis que no estigui incorporat al Gnank, feu-m'ho saber
afegint un ticket a l'apartat [**Issues**](https://github.com/mcornella/gnank/issues) — o també el podeu afegir vosaltres mateixos a la variable `_codiscarrera` de l'arxiu [`src/gui.py`](https://github.com/mcornella/gnank/blob/master/src/gui.py#L337-L348).

La informació actualitzada dels màsters impartits es troba a http://www.fib.upc.edu/fib/masters.html