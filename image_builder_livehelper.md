#### <a href="" id="livehelper">LiveHelper</a>

##### <a href="" id="descripcion">Descripción</a>

LiveHelper es el sistema de generación de imágenes live de Debian. Son un conjunto de scripts alojados en */usr/bin/lh\** y que cada uno separa las distintas fases que componen la construcción de la imagen.

Pero la versión para Debian tal cual no nos servía, así que hemos tenido que modificarlo un poco para que construyese imágenes casi totalmente idénticas a las de Ubuntu. Además, se corrigieron algunos bugs que nos impedían crear una imagen de Ubuntu correcta. En la sección de ChangeLog, se listan los cambios que se han hecho.

##### <a href="" id="live-helper-guadalinex_changelog">live-helper-guadalinex ChangeLog</a>

-   Añadido soporte para gfxboot. En Debian se usaba syslinux a pelo, y este no permitía gráficos VESA, aunque hoy en día ya lo hace.

-   Añadido soporte para crear “live.manifest” (paquetes que están en el sistema live, pero no todos tienen que quedar en el sistema instalado).

-   Quitada la configuración por defecto de apt para instalar recommends. Instalaba muchos más paquetes de los deseados. (esto habría que pulirlo, no se en que estaba pensando cuando lo hice como lo hice)

A parte de esto, en el entorno de configuración se ha añadido mucha configuración para que la iso quede más parecida a la de Ubuntu.


