### <a href="" id="introduccion">INTRODUCCIÓN</a>

Para facilitar la tarea de los usuarios que ayudáis con las pruebas de versiones alpha y beta, y para su uso por parte del equipo de control de calidad, existe una lista de tests en <a href="http://forja.guadalinex.org/webs/guadalinexv5/doku.php?id=test_de_calidad" class="uri" class="urlextern" title="http://forja.guadalinex.org/webs/guadalinexv5/doku.php?id=test_de_calidad">http://forja.guadalinex.org/webs/guadalinexv5/doku.php?id=test_de_calidad</a>

Esta lista de tests debe repasarse con cada nueva versión para incluir nuevas pruebas o complementar las que ya existen.

Ubuntu tiene una iniciativa similar, en algunos casos muy detallada <a href="https://wiki.ubuntu.com/Testing" class="uri" class="urlextern" title="https://wiki.ubuntu.com/Testing">https://wiki.ubuntu.com/Testing</a>

### <a href="" id="resumen_de_sugerencias_y_comentarios">RESUMEN DE SUGERENCIAS Y COMENTARIOS</a>

-   Añadir pruebas para los suplementos. Comprobar por ejemplo que un disco opcional hace saltar la aplicación de instalación de paquetes.

-   Añadir comprobación para las actualizaciones: ¿deja una actualización inaccesible un sistema operativo? Reescribe correctamente el grub?

-   El sources.list tiene las marcas apropiadas para Watermain

-   Aspecto: alguna opción o icono deja de verse al resaltarla con el ratón

-   Está incluido el manual actualizado?

-   Añadir tipos de fichero: mpeg4, zip, svg, deb, mdb (MS-Access)

-   ¿La página de inicio del navegador dirige a URLs correctas?

-   ¿La ayuda de Gnome dirige a páginas correctas?

-   ¿Salta el diálogo de primer arranque tras la instalación?

-   ¿Responde el navegador a URLs tipo apt:// ? ¿ y e2dk:// ?

-   ¿Está sincronizada la versión CD/DVD con los repositorios?

##### <a href="" id="ideas">Ideas:</a>

-   Estudiar la posibilidad de crear una herramienta de comprobación automática en los casos que sea posible. Por ej: ¿ Tiene el sources.list las marcas necesarias para que watermain funcione? Si resulta que todo está correcto, la herramienta no debe quejarse.

-   Estudiar las extensiones y tipos de ficheros propios de otros sistemas operativos y aplicaciones nativas de ellos y que son poco conocidos en los entornos Linux(ficheros de Nero, iTunes, .ape, etc).

### <a href="" id="conclusiones">CONCLUSIONES</a>

Las sugerencias de comprobación aquí descritas se van a incluir en la lista que se ha usado en Guadalinex V5. Además se estudiarán la posibilidad de incluir conversores de formato (p. ej, como se viene haciendo con los archivos .mdb con la aplicación mdb2odb


