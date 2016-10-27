#### <a href="" id="buildbot">BuildBot</a>

Se ha usado exactamente la misma versión que en Gv5, puesto que no se disponía de tiempo para adaptar las clases que se desarrollaron para la última versión de BB.

Paso a comentar que se ha tocado y por qué:

-   custombuildsteps.py: Se han eliminado todos los pasos antiguos (lig, mergerepo, buildimage) y se han dejado solamente *livehelper y pbuildpkg*.

    -   livehelper: El script que lanza *livehelper* ya se encarga de hacer la inclusión de paquetes al repositorio además de la construcción de la imagen.

    -   pbuildpkg: En vez de usar debuild, usa pdebuild, como ya se ha comentado.

-   guadalinex.py: Actualizado para usar los comandos apropiados para livehelper y pdebuild

-   master.cfg: Actualizada la configuración y configurados los 2 únicos pasos actuales.


