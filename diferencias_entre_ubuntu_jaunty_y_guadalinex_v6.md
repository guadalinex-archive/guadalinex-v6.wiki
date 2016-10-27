<a href="" id="diferencias_entre_ubuntu_jaunty_y_guadalinex_v6">Diferencias entre Ubuntu Jaunty y Guadalinex V6</a>
===================================================================================================================

Guadalinex V6 está basada en la versión 9.04 de Ubuntu, también conocida como Jaunty Jackalope. Pero se han cambiado algunas características para adaptarlas al usuario tipo de Guadalinex.

En algunas ocasiones los cambios han sido cambios de aspecto, cambios de configuraciones del sistema o de programas concretos, o incluso se han añadido o quitado programas y funcionalidades a la lista original que trae de forma predeterminada Ubuntu.

<a href="" id="diferencias_tecnicas_entre_ubuntu_jaunty_y_guadalinex_v6">Diferencias técnicas entre Ubuntu Jaunty y Guadalinex V6</a>
-------------------------------------------------------------------------------------------------------------------------------------

### <a href="" id="programas_o_caracteristicas_cambiadas">Programas o características cambiadas</a>

-   **Notificaciones**: En Ubuntu se usa el nuevo **notify-osd** desarrollado por Canonical, mientras que Guadalinex usa el **notification-daemon** de GNOME. **notify-osd** aún no contempla las notificaciones interactivas.

-   **Actualizaciones automáticas**: Se ha dejado el comportamiento que tenía antes Ubuntu y Guadalinex respecto a las actualizaciones automáticas de software.

-   **Reproductor de vídeo**: Ubuntu usa **Totem** y Guadalinex usa **VLC**.

-   **Contenidos de ejemplo**: Se han puesto unos propios, *en castellano*.

-   **Migración de datos de usuarios desde otros sistemas operativos**: En Ubuntu se migran los datos durante la instalación con el **migration-assistant** y en Guadalinex no se hace durante la instalación, pero cuanta con una aplicación propia de migración de datos: **<a href="http://forja.guadalinex.org/webs/amigu/" class="urlextern" title="http://forja.guadalinex.org/webs/amigu/">Amigu</a>** más completa y compatible incluso con Windows Vista.

-   **Instalador**: El instalador de Guadalinex es el mismo que el de Ubuntu, pero se han eliminado los pasos en los que se pregunta por el idioma, zona horario, tipo de teclado (español) y la migración de datos, por conocer ya los datos y simplificar la instalación a nuestros usuarios.

-   **Iconos del escritorio**: En Ubuntu se ha optado desde hace varias ediciones por tener un escritorio limpio de iconos, mientras que en Guadalinex se han mantenido los iconos de acceso directo al «*Equipo*», al directorio del usuario, a la guía de usuario de Guadalinex y a las dos aplicaciones de uso más común, *Firefox* y *OpenOffice.org*.

-   **Cambio en el comportamiento de Nautilus**: Ubuntu, abre por defecto un nautilus cuando un medio extraible se monta, pero dado que en Guadalinex usamos Hermes para notificar esto, no tenía sentido, además de parecernos demasiado intrusivo.

-   **Añadidos manejadores de URI**: Se han añadido manejadores extra como:

    -   cddar → rhythmbox

    -   feedr → rhythmbox

    -   ed2kr → amule

    -   callto → ekiga

### <a href="" id="programas_o_caracteristicas_anadidas">Programas o características añadidas</a>

Éstas son funcionalidades que no viene en CD de Ubuntu Jaunty:

-   **Hermes**: Sistema de notificación de cambios de hardware. Por ejemplo cuando se conectan o desconectan dispositivos (memorias USB, lectores de tarjetas, reproductores de MP3, ratones USB, etc) en el equipo.

-   **<a href="./manual-indice" class="wikilink1" title="manual:indice">Manual de Guadalinex V6</a>**: Una amplía guía orientado al usuario no técnico que explica qué es y cómo usar cada una de las partes del sistema operativo (*Guadalinex*).

-   **Mount-systray**: Pequeña aplicación que muestra si tienes dispositivos (memorias o discos USB, CD, DVD, etc) montados y te permite, de una forma sencilla, desmontarlos.

-   **Traducciones**: Se han añadido las últimas traducciones del escritorio y que aún no están integradas en Ubuntu Jaunty. Son muchos los cambios y mejoras en las traducciones.

-   **Guadalinex first start**: Pequeño recorrido por el escritorio Guadalinex y sus características que se muestra la primera vez que se arranca, tras la instalación.

-   **Visualizador del contenido del disco para el instalador (Ubiquity)**: Guadalinex le ha añadido una pestaña al instalador en la parte en que dices en qué disco o parte de él deseas instalar, que te permite ver el contenido actual de tu disco. Esto te permite evitar errores típicos en los que seleccionas el disco o partición que no es y así evitar desastres con los datos que estos contengan.

-   **Voces en español**: <a href="http://forja.guadalinex.org/repositorio/projects/hispavoces/" class="urlextern" title="http://forja.guadalinex.org/repositorio/projects/hispavoces/">Voces libres desarrolladas para Guadalinex</a> pero que se pueden usar en cualquier distribución de GNU/Linux y que permiten mejorar la accesibilidad para invidentes además de hacer programas más interactivos. Las única voz que existía en español era de una calidad bastante mala (y sólo masculina) lo que impedía un uso ágil del sistema.

-   **Fuentes libres**: Son fuentes de texto de libre uso y distribución que permiten personalizar mejor los textos que editemos.

-   **Guadalinex eadmin**: Un conjunto de programas y configuraciones que permiten realizar operaciones electrónicas seguras con la Administración sin necesidad de realizar configuraciones manualmente ni instalar más software. Esto incluye soporte para lectores de tarjetas de certificado o criptográficas como el actual DNI electrónico.

-   **Códecs de vídeo y audio**: Guadalinex viene de serie con los códecs necesarios para reproducir casi cualquier formato de vídeo y audio. En Ubuntu y por problemas de patentes en algunos países no se instalan de serie, pero en España es posible instalar dichos códecs así que se instalan en la versión estándar de Guadalinex para facilitar al usuario el disfrute de cualquier contenido multimedia.

-   **Java**: Guadalinex lleva de serie la versión libre de *Sun Microsystems* de Java, para poder usar cualquier aplicación Java que lo requiera sin necesidad de instalarlo.

-   **Wine**: Wine es un programa que permite instalar y ejecutar muchas (no todas) aplicaciones de *MS Windows* diréctamente desde Guadalinex.

-   **Reproducción de DVD originales**: En otros países no es legal tener instalado y usar el software necesario para reproducir *DVD originales* en un ordenador, pero en España no, por eso hemos incluido la librería que lo permite (**libdvdcss2**). En resumen, en Guadalinex se puede reproducir, sin necesidad de instalar ni configurar nada un DVD original.

-   **Cálculo de suma MD5 con el botón derecho**: Se ha creado una pequeña funcionalidad que permite desde el navegador de ficheros, poniendo el ratón sobre un archivo de tipo *iso* (imagen de CD o DVD), obtener la <a href="http://es.wikipedia.org/wiki/MD5" class="urlextern" title="http://es.wikipedia.org/wiki/MD5">suma MD5</a> que sirve para comprobar la integridad del mismo.

-   **Gimp**: Guadalinex considera el programa Gimp (programa de retoque fotográfico profesional) es un programa útil y demandado por sus usuarios por lo que viene instalado de serie.

-   **GNUPaint**: Un programa muy sencillo para realizar dibujos y diagramas no muy complejos o que necesiten características o conocimientos avanzados. Este programa también se ha añadido al DVD de Guadalinex.

-   **VPN**: Se ha añadido el software necesario para que se puedan crear conexiones *VPN* de forma sencilla utilizando el gestor de redes *Network-Manager*.

-   **Compartición de archivos con Windows: Samba** Guadalinex tiene instalado el soporte para *Samba*, un software libre que permite compartir archivos con *MS Windows* y otros *GNU/Linux*. Esto permite que se pueda utilizar (sin necesidad de instalar ni configurar nada, la característica existente en Ubuntu de «*Carpetas compartidas*».

-   **Copias de seguridad con Backintime**: En Guadalinex se ha añadido un programa que permite realizar (de forma sencilla) copias de seguridad de los documentos del usuario o incluso del sistema.

-   **Recuperación del arranque con Gru**: *Gru* es una pequeña utilidad (que sólo aparece en el DVD en modo demostración) que sirve para recuperar el arranque cuando éste se estropea, por ejemplo, al instalar MS Windows u otro sistema operativo después de haber instalado Guadalinex u otro *GNU/Linux*.

-   **Grubaker**: al instalar Guadalinex junto a otros sistemas, automáticamente se instala un menú de arranque que permite elegir el sistema que utilizaremos cada vez. Con **Grubaker** es posible editar este menú y cambiar las descripciones o seleccionar el sistema que arrancará por defecto.

-   **aMSN**: *aMSN*, como muchos sabrán es un programa que se asemeja bastante al *MSN* o *Messenger* de Microsoft y que sirve precisamente para comunicarse con otros usuarios que usen dicho programa. La razón de incluirlo teniendo otros programas que permiten comunicarse con *MSN* es que muchos de los usuarios de Guadalinex son asiduos del programa de Microsoft y se encuentran mucho más cómodos con el *aMSN*.

-   **aMule**: Este programa de compartición de archivos (o *P2P*) es muy similar a sus equivalentes en otros sistemas operativos y puesto que es posiblemente el sistema de compartición más extendido entre los usuarios y que esta es una de las actividades más extendidas entre los usuarios domésticos, Guadalinex lo incluye para que los nuevos usuarios vean que pueden realizar las mismas actividades en GNU/Linux sin necesidad de hacer nada especial ni tener conocimientos técnicos.

-   **VNC**: un popular sistema de control remoto del escritorio. Permite, bajo autorización del usuario, que otro usuario en la red pueda ver e incluso trabajar con el escritorio de Guadalinex.

-   **Creación de VideoCD (VCD)**: En Guadalinex se ha añadido el software necesario (*vcdimager*) para que el programa de creación y grabacion de CD y DVD (*Brasero*) pueda crear y grabar <a href="http://es.wikipedia.org/wiki/Video_CD" class="urlextern" title="http://es.wikipedia.org/wiki/Video_CD">VideoCD</a>.

-   **Firestarter**: un firewall con asistentes para proteger una red casera o de negocio.

-   **Perfiles de accesibilidad**: es posible instalar Guadalinex con distintos perfiles que adaptan el sistema automáticamente para su uso por discapacitados visuales, auditivos…

-   **Plugin para el Gedit para leer textos**: una demostración del uso de las voces sintéticas. Con este complemento activo, basta con escribir un texto en el editor **Gedit** y pulsar *Sintetizar* para nos lo lea en voz alta.

-   **Lemurae**: Programa de consulta de palabras en español en el diccionario web de la *RAE* (*Real Academia Española*)

-   **Redimensionar y rotar imágenes con el ratón derecho**: Se ha añadido una pequeña utilidad (el *nautilus-image-converter*) que permite que si se pulsa el botón derecho del ratón sobre una imágen se pueda redimensionar o rotar la misma, sin necesidad de tener que abrir un programa de edición de imágenes.

-   **Avidemux**: Programa de edición de vídeo y audio.

-   **Configuración de drivers wifi de Windows**: En Guadalinex se ha incluído una utilidad gráfica que permite al usuario que tenga terjetas de red inalámbricas (*wifi*) que sólo funcionen con *drivers* de MS Windows, o que funcionen mejor con éstas, poder configurarlas.

-   **Servidor de SSH**: En Ubuntu no viene instalado el servidor SSH (un programa que permite acceder de forma segura desde otro ordenador). En Guadalinex sí, eso sí, viene desactivado para evitar que el usuario tenga «puertas» (aunque sean seguras) abiertas sin saberlo. Pero el tenerlo instalado permite que sea más sencilla una posible assitencia técnica remota.

-   **Conexión con escritorios remotos**: Añadido soporte para conectarse a escritorios remotos mediante los protocolos *RDP*, *VNC* y *XDMCP*.


