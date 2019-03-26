### Requisits comuns:

 1. Instal·lar [MSYS2](https://msys2.github.io).

 2. Actualitzar MSYS2: executar `pacman -Syuu` fins que acabi d'instal·lar, reiniciar el
    terminal i tornar a executar la mateixa comanda fins que ja no instal·li més actualitzacions.

 3. Instal·lar les dependències:

    ```
    pacman -S base-devel mingw-w64-x86_64-toolchain mingw-w64-x86_64-gtk3 mingw-w64-x86_64-python3{,-gobject,-pip}
    ```

    Si volem compilar la versió de 32 bits, canviar `x86_64` per `i686`, la versió equivalent de MINGW32:
 
    ```
    pacman -S base-devel mingw-w64-i686-toolchain mingw-w64-i686-gtk3 mingw-w64-i686-python3{,-gobject,-pip}
    ```


### Itinerari PyInstaller

#### Requisits:

 1. Instal·lar [PyInstaller](https://pyinstaller.readthedocs.io): `pip3 install pyinstaller`.

 2. Descarregar les dependències GTK+3 per PyInstaller—[versió reduïda per al Gnank](gtk3-pyinstaller.7z)
    (veure punt 5 del procés de compilació).

#### Procés de compilació:

1. Obrir el terminal MINGW: escriure MINGW al menú d'inici i triar la versió escollida (32 o 64 bits).

2. Amb el mòdul PyInstaller es crea un executable del programa i tots els fitxers necessaris per
   executar-lo. Per fer-ho, des de la carpeta principal del projecte, executem la comanda:

   `pyinstaller gnank.spec`

   Això crearà una carpeta `gnank` dins la carpeta dist on hi haurà l'executable i les
   diferents llibreries i arxius necessaris per l'execució. Tot i així no les troba totes, així que
   necessitarem afegir-hi les que no ha trobat.

3. Copiar el contingut de la carpeta `dist/gnank` a la carpeta `dist/`, i borrar la carpeta `dist/gnank`.

4. Borrar recursos innecessaris: de la carpeta `dist/`, borrem les carpetes `share/` i les carpetes
   `_struct-cpython-37m` i `zlib-cpython-37m`. Aquestes últimes es creen per error i és possible que en
   una versió més nova de PyInstaller no les creï.

5. Obrir les dependències GTK+3 baixades anteriorment i copiar tot el contingut dins la carpeta `dist/`.

6. Si tot ha anat bé, podrem executar el gnank des de l'executable **gnank.exe** contingut a la carpeta
   `dist`. Verificar que totes les funcionalitats s'executen correctament.


### Itinerari cx_Freeze

#### Requisits:

 1. Instal·lar [cx_Freeze](https://cx-freeze.readthedocs.io): `pip3 install cx_Freeze`.

 2. Descarregar les dependències GTK+3 per cx_Freeze—[versió reduïda per al Gnank](gtk3-cx_Freeze.7z)
    (veure punts 4 i 5 del procés de compilació).

#### Procés de compilació:

1. Obrir el terminal MINGW: escriure MINGW al menú d'inici i triar la versió escollida (32 o 64 bits).

2. Amb el mòdul cx_Freeze es crea un executable del programa i tots els fitxers necessaris per
   executar-lo. Per fer-ho, des de la carpeta principal del projecte, executem la comanda:

   `python3 setup.py build`

   Això crearà una carpeta `exe.XXXXX` dins la carpeta build on hi haurà l'executable i les
   diferents llibreries i arxius necessaris per l'execució.

3. Copiar la carpeta `exe.XXXXX` creada anteriorment a fora la carpeta `build`, amb nom `dist`.

4. (Opcional) borrar llibreries duplicades: a dins la carpeta `dist`, buscar tots els arxius `.dll`
   creats, i eliminar els duplicats que ja siguin a la carpeta del nivell superior (on hi ha l'arxiu
   gnank.exe). Això evita que hi hagi un excés de pes degut a llibreries duplicades.

   Si estem compilant la versió de 64 bits, també podem borrar la carpeta `lib` sencera i substituir-la
   per la carpeta `lib` de les dependències GTK+3 descarregades en el punt 5 de la secció anterior.

5. Borrar la carpeta `share` de dins la carpeta `dist`, i substituir-la per la carpeta `share` de les
   dependències GTK+3 descarregades en el punt 5 de la secció anterior. Això incorporarà les icones
   i els arxius de localització que fa servir el Gnank.

6. Si tot ha anat bé, podrem executar el gnank des de l'executable **gnank.exe** contingut a la carpeta
   `dist`. Verificar que totes les funcionalitats s'executen correctament.


### Empaquetat (NSIS)

1. Instal·lar [NSIS](https://nsis.sourceforge.io/Main_Page).

2. Empaquetar la carpeta `dist` en un sol executable mitjançant NSIS i l'script de configuració `gnank.nsi`
   de la carpeta [paquets/win32](https://github.com/mcornella/gnank/tree/master/paquets/win32).
