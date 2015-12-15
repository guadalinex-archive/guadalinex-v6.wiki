Por cada versión, se pasarán las pruebas definidas en [Test de calidad](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Test_de_calidad-%5BGuadalinex-V6%5D) y se relacionarán aquí los resultados de cada test.

| Version | Fecha Version | Fecha Test | Responsable | Control de Errores | Fecha Validación |
|---|---|---|---|---|---|
 Alpha 1 | 01/04/2009 | 07/05/2009 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | 07/05/2009 |
 Beta 1  | 11/05/2009 | 15/05/2009 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | 15/05/2009         |
 RC 1 | 26/05/2009 | 29/05/2009 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | 01/06/2009  |
 RC 2 | 05/06/2009 | 09/06/2009 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) |09/06/2009 |
 RC 3 | 10/06/2009 | 11/06/2009 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) | 15/06/2009 | 
 Definitiva| 19/06/2009 | 24/06/2009 | Calidad | [Ver](http:forja.guadalinex.org/webs/guadaqual/my_view_page.php) |24/06/2009 | 






Arranque en modo Live 
====
| Elemento a probar | 07/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ El CD/DVD arranca ? |SI |SI |SI |SI |SI |SI |
 ¿ Aparece algún mensaje de error durante la pantalla de inicio gráfica (*splash*) ? |NO  |NO |NO |NO |NO| NO|
 ¿ Llega a verse bien el escritorio? |SI  |SI | SI|SI |SI |SI|
 ¿ La resolución de pantalla es correcta ? |SI  | SI |SI |SI |SI |SI|
 ¿ Detecta la red correctamente cuando hay un servidor DHCP disponible ?|SI  |SI |SI |SI |SI |SI|
 ¿ La lista de paquetes está actualizada ? |SI  | SI | SI |SI |SI |SI|
 ¿ Sobra algún servicio en background ? |[BUG 1925](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1925) | [BUG 2020](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2020)| NO | NO| NO|NO|]
































 Instalación 
===
| Elemento a probar | 16/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Ha podido completar el proceso de instalación? (hasta la expulsión del CD y el rearranque del equipo) |SI | SI | SI | SI|SI|SI|
 ¿ Se conservan íntegros los demás sistemas operativos ? |SI  |SI| SI | SI| SI|SI|
 ¿ El menú de arranque (grub) permite acceder a los demás sistemas ? |SI  | [BUG 2027](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2027) |SI | [BUG 2116](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2116)| [BUG 2136](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2136) |[BUG 2136](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2136)
 ¿ La instalación informa del progreso al usuario? | [BUG 1943](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1943) |SI |SI |SI |SI |SI|
 ¿ La instalación detecta correctamente otros Sistemas Operativos y permite la migración de datos ? |SI | [BUG 2024](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2024) | N/A* | N/A* |N/A* |N/A*|
 ¿ Durante la instalación aparecen mensajes en Inglés ? | - | - | - |[BUG 2119](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2119) |[BUG 2119](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2119) |[BUG 2170](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2170) |

| ¿ Se pueden reformatear particiones en... | 16/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ VFAT ? |SI |SI | SI | SI| SI|SI|
 ¿ NTFS ? (incluyendo las variaciones de Windows Vista) |SI |SI |SI |SI |SI |SI|
 ¿ EXT2 ? |SI  |SI |SI |SI |SI |SI|
 ¿ EXT3 ? |SI  |SI |SI |SI |SI |SI|
 ¿ ReiserFS ? |[BUG 1986](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1986)*|[BUG 1986*](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1986) | [BUG 1986](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1986)* | [BUG 1986*](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1986) | [BUG 1986](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1986)* |[BUG 1986*](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1986) |

| ¿ Hay rastros de archivos temporales en la versión instalada ? | 16/04/2009 |15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 /tmp |NO | NO| NO|NO |NO |NO |
 resolv.conf |NO | NO| NO| NO| NO |NO |

| Pruebas de usuario | 07/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 |24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ El usuario de instalación se ha creado correctamente ? |SI  |SI  |SI  |SI  |SI  |SI  |
 ¿ Puede iniciar sesión y acceder a su directorio personal ? |SI  |SI  |SI  |SI  |SI  |SI  |
 ¿ Tiene el usuario creado permisos de administración ? |SI  |SI |SI  | SI |SI  |SI  |
 ¿ Sobra algún usuario ?  |NO  |NO |NO |NO |NO |NO |
 Caso de haber conservado la partición /home de una versión previa:| ver siguientes ||||||
 ¿ Se han conservado los directorios de usuario y su contenido? |SI  | SI | SI| SI |SI |SI |
 ¿ Conserva su configuración de escritorio ? |SI  | SI | SI| SI |SI|SI |
 ¿ Observa un comportamiento anómalo de alguna de las aplicaciones que utilizaba en la versión previa? |NO | NO |NO | NO |NO|NO|
 ¿ Son correctos los requerimientos mínimos de hardware especificados ? |SI  | SI | SI| SI |SI|SI |


















 Escritorio 
===

| Pruebas | 06/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Es correcto el fondo de pantalla ? | SI| SI |SI| SI|SI|SI|
 ¿ Se identifica un portátil y muestra los iconos de gestión de energía en caso de carga o descarga de la batería ? |[BUG 1973](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1973) | SI |SI  | [BUG 2114](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2114) |SI|SI|]
 ¿ Hay un botón que sirva claramente para apagar ? |SI |SI |SI  | SI| SI| SI|
 ¿ Hay iconos para las tareas más importantes ? |[BUG 1923](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1923) | SI| SI| SI |SI |SI |
 ¿ El menú muestra la descripción y el nombre de cada programa ? | [BUG 1954](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1954)  | [BUG 2016](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2016)| SI | [BUG 2125](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2125)|[BUG 2125](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2125) |[BUG 2148](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2148) |
 ¿ Hay alguna aplicación en el menú que no llegue a arrancar correctamente o produzca mensajes de error ? |NO  | NO | NO| NO | NO |NO|












 Aplicaciones 
===
| Comprobaciones | 06/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 |24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Están todas las aplicaciones solicitadas ? |[BUG 1990](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1990)  | SI | SI | SI| SI| SI|
 ¿ Hay utilidades para todas las tareas básicas de administración ? | [BUG 1989](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1989) | [BUG 2017 | SI | SI|SI|SI|]
 ¿ Están traducidas ? | [BUG 1936](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1936) |SI |[BUG 2073*](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2073) | [BUG 2110](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2110) |[BUG 2110](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2110) |[BUG 2149](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2110) |
 ¿ Permiten usar caracteres españoles y el euro ? |SI  |SI | SI| SI| SI|SI|














 Conectividad 
===
|¿ Es posible conectarse a Internet... | 16/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Con modem ADSL ? |SI |SI | SI |SI|SI| SI|
 ¿ Con router ? |SI |SI | SI | SI |SI|SI|
 ¿ Con modem RTB ? |SI |[BUG 2018](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2018)| [BUG 2018](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2018))|[BUG 2018](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2018)|[BUG 2018](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2018)|[BUG 2151](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2151)|
 ¿ Con WIFI ? |SI  |SI | SI | SI | SI| SI|
 ¿ Con GPRS/UMTS ? |SI | SI| SI | SI |SI|SI|

| Navegadores | 16/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 |11/06/2009 |
|---|---|---|---|---|---|
 ¿ Están asignados correctamente los tipos MIME en nautilus y en el navegador de Internet ? |SI | SI | SI| SI| SI|
 ¿ Están personalizados los favoritos del navegador ? | [BUG 1987](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1987) | SI | SI | SI| SI|
















 Formatos de Audio y vídeo 
===
| ¿ Se pueden reproducir todos los formatos de audio ? | 29/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 |  11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 CD de música |SI |SI |SI |SI |SI |SI |
 MP3 |SI |SI |SI |SI |SI |SI |
 OGG |SI |SI |SI |SI |SI |SI |
 Flac |SI |SI| SI | SI |SI |SI |
 MPC |SI |SI |SI |SI |SI |SI |
 AAC |SI | SI| SI |SI |SI |SI |
 AIF |SI |SI |SI |SI |SI |SI |
 ASF |SI |SI |SI |SI |SI |SI |
 AU  |SI |SI |SI |SI |SI |SI |
 WMA |SI |SI |SI |SI |SI |SI |
 APE |SI |SI |SI |SI |SI |SI |
 RealAudio |SI |SI |SI |SI |SI |SI |


| ¿ Se pueden reproducir todos los formatos de vídeo ? | 29/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 |24/06/2009 |
|---|---|---|---|---|---|---|
 DVD CSS (protegido) |[BUG 1983](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1983)|[BUG 2019](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2019)| SI | SI |SI |SI |]
 VideoCD (VCD, SVCD) |SI |SI |SI |SI |SI |SI |
 CVCD |SI |SI |SI |SI |SI |SI |
 KVCD |SI  |SI |SI |SI |SI |SI |
 DivX |SI |SI |SI |SI |SI |SI |
 Xvid |SI  |SI |SI |SI |SI |SI |
 Mpg |SI |SI |SI |SI |SI |SI |
 OGG |SI |SI |SI |SI |SI |SI |
 WMV |SI |SI |SI |SI |SI |SI |
 RealVideo |SI  |SI |SI |SI |SI |SI |
 Quicktime |SI |SI |SI |SI |SI |SI |
 H.264 Mpeg 4 (HD Vídeo) |SI |SI | SI |SI |SI |SI |
 MP4 |SI |SI |SI |SI |SI |SI |

| ¿ Hay visores/editores para los archivos más usuales ? | 29/04/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 |24/06/2009 |
|---|---|---|---|---|---|---|
 PDF |SI  |SI |SI |SI |SI |SI |
 DOC |SI  |SI |SI |SI |SI |SI |
 RTF |SI |SI |SI |SI |SI |SI |
 XLS |SI  |SI |SI |SI |SI |SI |
 PPT |SI  |SI |SI |SI |SI |SI |
 CHM |SI  |SI |SI |SI |SI |SI |
 ODT |SI |SI |SI |SI |SI |SI |
 ODS |SI |SI |SI |SI |SI |SI |
 ODP | SI |SI |SI |SI |SI |SI |
 PS  |SI |SI |SI |SI |SI |SI |
 JPG | SI |SI |SI |SI |SI |SI |
 PNG |SI  |SI |SI |SI |SI |SI |
 GIF |SI  |SI |SI |SI |SI |SI |
 BMP |SI |SI |SI |SI |SI |SI |












 Funcionalidades 
===
| Operaciones habituales | 06/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Se puede apagar el ordenador ? |SI |SI | SI |SI |SI |SI |
 ¿ Se puede suspender y recuperar ? |SI |SI | SI |SI |SI |SI |
 ¿ Se puede hibernar y recuperar ? |SI  |SI | SI |SI |SI |SI |
 ¿ Se puede acceder a discos compartidos ? |SI |SI | SI | SI |SI |SI |
 ¿ Se puede acceder a impresoras compartidas ? |SI  |SI | SI | SI |SI |SI |
 ¿ Se pueden compartir discos ? |SI |SI | SI | SI|SI |SI |
 ¿ Se pueden compartir impresoras ? |SI |SI | SI |SI |SI |SI |
 ¿ Se puede acceder a una disquetera ? |SI  |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI | SI |SI |SI |
 ¿ Se puede acceder a un CD/DVD ? |SI |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI |SI |SI |SI |
 ¿ Se puede acceder a una memoria USB ? |SI |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI |SI |SI |SI |
 ¿ Se puede acceder a otras particiones ? |SI |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI |SI |SI |SI |
 ¿ Funciona bien un ratón (incluida rueda) ? |SI | SI| SI |SI |SI |SI |
 ¿ Se puede configurar una impresora e imprimir ? |SI |SI | SI |SI |SI |SI |
 ¿ Se puede ver la TV (digital/analógica) con una sintonizadora ? |[BUG 1970](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1970) | SI | SI| SI|SI |SI |
 ¿ Funciona la aceleración 3d en hard soportado ? |SI |SI | SI |SI |SI |SI |
 ¿ Se puede acceder a las fotos al conectar una cámara digital ? |SI |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI |SI |SI |SI |
 ¿ Se puede acceder a ficheros al conectar un reproductor MP3 ? |SI |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI |SI |SI |SI |
 ¿ Se puede gestionar la música/fotos/video al conectar un iPod ? |SI |[BUG 2006](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2006)| SI |SI* |SI*|SI |
 ¿ Se puede grabar DVD/*VCD a partir de ficheros de video ? |[BUG 1972](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1972) | [BUG 2023](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2023)|[BUG 2081](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2081) |[BUG 2081](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2081)|[BUG 2081](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2081) |[BUG 2081](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2081) |
 ¿ Se puede copiar un CD de datos ? |SI  | SI | SI |SI | SI |SI |
 ¿ Se puede grabar un DVD de datos ? |SI | SI | SI |SI |SI |SI |
 ¿ Se pueden hacer copias de seguridad de vídeos en DVD ? | SI | SI | SI |SI |SI |SI |
 ¿ Se puede grabar sonido con el micrófono ? |SI | SI | SI |SI |SI |SI |
 ¿ Se puede usar una webcam ? |SI | SI | SI  | SI |SI |SI |
 ¿ Se detectan dispositivos por Bluetooth ? |SI  | SI | SI| SI |SI |SI |
 ¿ Se pueden transferir ficheros por Bluetooth ? |SI | SI | SI |SI |SI |SI |
 ¿ Se puede usar un teléfono móvil como módem vía Bluetooth ? |SI* | SI* | SI* | SI* |SI* |SI* |
 ¿ Se pueden sincronizar agendas/contactos/tareas con una PDA/Smartphone ? | [BUG 1974](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1974) | [BUG 2022](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2022) | [BUG 2022](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2022)|[BUG 2022](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2022)|[BUG 2022](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2022)|[BUG 2022](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2022)|



















 Aspecto 
===
| Personalización de Guadalinex | 07/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Está personalizada la pantalla de ISOLINUX ? |SI | SI | SI | SI |SI |SI |
 ¿ Está personalizada la pantalla de USPLASH ? |[BUG 1994](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1994) | SI | SI | SI |SI |SI |
 ¿ Está personalizada la pantalla de login (GDM) ? |[BUG 1922](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1922) | SI | SI | SI |SI |SI |
 ¿ El tema de Gnome es acorde con el escritorio ? |SI | SI | SI |SI |SI |SI |
 ¿ Está personalizada la página de inicio del navegador ? | [BUG 1955](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1955) |[BUG 2008](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2008) |[BUG 2053](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2053)| SI |SI |SI |
 ¿ Está personalizada la página de prueba de impresión ? |[BUG 1971](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1971) | SI | SI | SI |SI |SI |
 ¿ Hay ejemplos de varios tipos de fichero en el directorio de usuario ? |[BUG 1992](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1992) | [BUG 2021](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2021) | SI| SI |SI |SI |]
 ¿ Estan disponibles los tipos de letra requeridos ? |SI | SI | SI |SI |SI |SI |
 ¿ Se encuentran configurados los tipos de letra por defecto adecuados ? |[BUG 1993](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1993) | SI | SI |SI |SI |SI |














 Accesibilidad 
===
| Ayudas del sistema | 07/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ Está incluido el sintetizador de voz en español ? |[BUG 1929](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1929)  | SI | SI |SI |SI |SI |
 ¿ Está incluido el magnificador ? |SI | SI |SI |SI |SI |SI |
 ¿ Está incluido el teclado en pantalla ? | [BUG 1924](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1924) | SI |SI |SI |SI |SI |
 ¿ Es fácil habilitar las opciones de accesibilidad ? |SI | SI |SI |SI |SI |SI |
 ¿ Existe el perfil de accesibilidad adecuado ? |SI |SI |[BUG 2080](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2080) |[BUG 2080](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2080) |[BUG 2080](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2080) |[BUG 2080](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2080) |



 Suplementos 
===
| Discos de Suplementos | 07/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 |
|---|---|---|---|---|---|---|
 ¿ El disco auto-arranca en en Windows y Linux ? |- |- | - | SI|SI|SI|
 ¿ Las aplicaciones se instalan ? |- |- | - |SI |SI|SI|
 ¿ Se visualiza correctamente el contenido en Windows ? |- |- | - |[BUG 2121](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2121) | [BUG 2121](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2121) |[BUG 2172](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2172) |













 Varios 
===

| Otras pruebas | 07/05/2009 | 15/05/2009 | 29/05/2009 | 09/06/2009 | 11/06/2009 | 24/06/2009 | 
|---|---|---|---|---|---|---|---|
 ¿ Son correctas las fuentes de paquetes (/etc/apt/sources.list) ? |[BUG 1942](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1942)| [BUG 2015](http://forja.guadalinex.org/webs/guadaqual/view.php?id=2015)| SI |SI | SI |SI |]
 ¿ El sources.list tiene las marcas apropiadas para Watermain ? |[BUG 1969](http://forja.guadalinex.org/webs/guadaqual/view.php?id=1969)| SI | SI |SI | SI |SI |
 ¿ Hay rastros de ficheros temporales o datos sobrantes ? | NO | NO | NO | NO| NO|NO|
 ¿ Salen correctamente los mensajes de errores del login, bootsplash, gnome? |SI  | SI | SI |SI | SI |SI |










 OBSERVACIONES 
=

N/A*:  No incluida en el instalador de Guadalinex. Trasladada a AMIGU en el escritorio.

[BUG 1986](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/BUG 1986-%5BGuadalinex-V6%5D)*: Herencia de Ubuntu. Se valorará la posibilidad de mejorarlo en Guadalinex.

SI*: Es necesario ejecutar una serie de acciones mediante linea de comandos.

SI*: No reconoce IPOD Touch

