 Crear un entorno de compilación de paquetes 
===

 Preparación 
====

Se instalan algunos paquetes necesarios:
<code bash>
 sudo apt-get update
 sudo apt-get install build-essential fakeroot devscripts debhelper cdbs ubuntu-dev-tools pbuilder cowdancer gdebi
</code>

Se crean los directorios de trabajo:
<code bash>
 mkdir -p ~/pbuilder/{result,build,base.cow,aptcache,hooks}
</code>

Se crea un archivo con las configuraciones propias para el ''pbuilder'' (''~/.pbuilderrc''):
<code bash>
COMPONENTS="main restricted universe multiverse"
BASETGZ=~/pbuilder/base.tgz
BASEPATH=~/pbuilder/base.cow
BUILDPLACE=~/pbuilder/build/
BUILDRESULT=~/pbuilder/result/
APTCACHE=~/pbuilder/aptcache/
HOOKDIR=~/pbuilder/hooks/
MIRRORSITE=http:v6.guadalinex.org/ubuntu
DISTRIBUTION=jaunty
DEBBUILDOPTS="-I.bzr"
DEBOOTSTRAPOPTS[0]='--variant=buildd'
PBUILDERSATISFYDEPENDSCMD="/usr/lib/pbuilder/pbuilder-satisfydepends-gdebi"
PDEBUILD_PBUILDER=cowbuilder
</code>

Añadimos un «hook» (un script que se ejecutará siempre que se genere un paquete) que compruebe los posibles fallos de paquetería del paquete que estamos generando, usando el programa ''lintian'':
<code bash>
 cat ~/pbuilder/hooks/B91lintian
!/bin/bash
 example file to be used with --hookdir
#
 run lintian on generated deb files
apt-get install -y --force-yes lintian
echo -e "\nChecking the package with lintian...\n\n"
lintian -IE --pedantic --allow-root /tmp/buildd/*.changes || exit 0
</code>

ste es una versión modificada de la que viene con el paquete ''pbuilder'' que mejora la calidad de los mensajes que se muestran y la legibilidad de los mismos. Es probablemente el más útil de los «hooks».

Además de éste podemos añadir algunos interesantes como ''debc'':
<code bash>
 cp /usr/share/doc/pbuilder/examples/B91debc ~/pbuilder/hooks/
</code>

ste lo que hace es mostrarte los archivos que instalará el paquete. Esto puede ser útil para saber si se instalan todos los archivos que esperas y en las rutas adecuadas. Muchas veces esto no se ve hasta que se detecta un error en el paquete y listando el contenido instalado en el sistema, se ve que falta algún archivo o que hay alguna ruta mal puesta.

Otro «hook» interesante es el siguiente:
<code bash>
 cp /usr/share/doc/pbuilder/examples/C10shell ~/pbuilder/hooks/
</code>

En ''pbuilder'', los paquetes se crean en un entorno *chroot* y si algo falla, se deshace dicho entorno y se termina de forma controlada. Esto está muy bien, pero evita que podamos comprobar los archivos que se generan durante la compilación del paquete (puesto que todos los archivos temporales se borran con el entorno) y así poder averiguar la posible raíz del error, o poder tocar configuraciones o, incluso, código del paquete para hacer pruebas rápidas y así ver la solución del problema que impidió la compilación.

 Extras 
=====

Hay otro «hook» que puede resultar interesante, aunque no imprescindible y no muy adecuado para compilaciones sucecivas o masivas, puesto que tarda bastante. Se trata de la ejecución de ''piupart'' al terminar de generar los paquetes.

Si queremos que se hagan algunas pruebas más para asegurarnos de que nuestro paquete no sólo se genera bien, sino que además se instala, actualiza y desinstala bien y algunas otras comprobaciones (como que si se crean enlaces, éstos no se queden rotos y pruebas similares), podemos añadir este «hook»:
*~/pbuilder/hooks/B91piuparts*<code bash>
!/bin/bash
 example file to be used with --hookdir
#
 run piuparts on generated deb files
apt-get install -y --force-yes piuparts
piuparts /tmp/buildd/*.deb | egrep --color 'DEBUG|ERROR|PASS|FAIL'

</code> 

 Creación del entorno de compilación 
====

Se crea el sistema mínimo en el que se realizarán las compilaciones:
<code bash>
 sudo cowbuilder --create
</code>

 Su uso 
====

La manera más típica de usar este entorno es cuando tenemos el código fuente de un paquete y queremos generarlo para la distribución que hemos especificado en la variable ''DISTRIBUTION'' (en nuestro caso *jaunty*), comprobando que se genera bien en un sistema limpio y que no da errores ni de paquetería ni de instalación, actualizacion, etc.

Lo único que tenemos que hacer para generar el paquete y que se hagan todas estas pruebas es entrar en el directorio fuente del paquete y llamar a ''pdebuild'', que es un «wrapper» del comando ''debuild'' con el que se generan paquetes, pero que lo llama dentro del entorno que hemos preparado anteriormente:
<code bash>
 cd directorio/del/paquete/
 pdebuild
</code> 
