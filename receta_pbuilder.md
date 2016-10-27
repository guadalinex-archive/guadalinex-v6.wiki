### <a href="" id="crear_un_entorno_de_compilacion_de_paquetes">Crear un entorno de compilación de paquetes</a>

#### <a href="" id="preparacion">Preparación</a>

Se instalan algunos paquetes necesarios:

``` code
$ sudo apt-get update
$ sudo apt-get install build-essential fakeroot devscripts debhelper cdbs ubuntu-dev-tools pbuilder cowdancer gdebi
```

Se crean los directorios de trabajo:

``` code
$ mkdir -p ~/pbuilder/{result,build,base.cow,aptcache,hooks}
```

Se crea un archivo con las configuraciones propias para el `pbuilder` (`~/.pbuilderrc`):

``` code
COMPONENTS="main restricted universe multiverse"
BASETGZ=~/pbuilder/base.tgz
BASEPATH=~/pbuilder/base.cow
BUILDPLACE=~/pbuilder/build/
BUILDRESULT=~/pbuilder/result/
APTCACHE=~/pbuilder/aptcache/
HOOKDIR=~/pbuilder/hooks/
MIRRORSITE=http://v6.guadalinex.org/ubuntu
DISTRIBUTION=jaunty
DEBBUILDOPTS="-I.bzr"
DEBOOTSTRAPOPTS[0]='--variant=buildd'
PBUILDERSATISFYDEPENDSCMD="/usr/lib/pbuilder/pbuilder-satisfydepends-gdebi"
PDEBUILD_PBUILDER=cowbuilder
```

Añadimos un «hook» (un script que se ejecutará siempre que se genere un paquete) que compruebe los posibles fallos de paquetería del paquete que estamos generando, usando el programa `lintian`:

``` code
$ cat ~/pbuilder/hooks/B91lintian
#!/bin/bash
# example file to be used with --hookdir
#
# run lintian on generated deb files
apt-get install -y --force-yes lintian
echo -e "\nChecking the package with lintian...\n\n"
lintian -IE --pedantic --allow-root /tmp/buildd/*.changes || exit 0
```

Éste es una versión modificada de la que viene con el paquete `pbuilder` que mejora la calidad de los mensajes que se muestran y la legibilidad de los mismos. Es probablemente el más útil de los «hooks».

Además de éste podemos añadir algunos interesantes como `debc`:

``` code
$ cp /usr/share/doc/pbuilder/examples/B91debc ~/pbuilder/hooks/
```

Éste lo que hace es mostrarte los archivos que instalará el paquete. Esto puede ser útil para saber si se instalan todos los archivos que esperas y en las rutas adecuadas. Muchas veces esto no se ve hasta que se detecta un error en el paquete y listando el contenido instalado en el sistema, se ve que falta algún archivo o que hay alguna ruta mal puesta.

Otro «hook» interesante es el siguiente:

``` code
$ cp /usr/share/doc/pbuilder/examples/C10shell ~/pbuilder/hooks/
```

En `pbuilder`, los paquetes se crean en un entorno *chroot* y si algo falla, se deshace dicho entorno y se termina de forma controlada. Esto está muy bien, pero evita que podamos comprobar los archivos que se generan durante la compilación del paquete (puesto que todos los archivos temporales se borran con el entorno) y así poder averiguar la posible raíz del error, o poder tocar configuraciones o, incluso, código del paquete para hacer pruebas rápidas y así ver la solución del problema que impidió la compilación.

##### <a href="" id="extras">Extras</a>

Hay otro «hook» que puede resultar interesante, aunque no imprescindible y no muy adecuado para compilaciones sucecivas o masivas, puesto que tarda bastante. Se trata de la ejecución de `piupart` al terminar de generar los paquetes.

Si queremos que se hagan algunas pruebas más para asegurarnos de que nuestro paquete no sólo se genera bien, sino que además se instala, actualiza y desinstala bien y algunas otras comprobaciones (como que si se crean enlaces, éstos no se queden rotos y pruebas similares), podemos añadir este «hook»: *~/pbuilder/hooks/B91piuparts*

``` code
#!/bin/bash
# example file to be used with --hookdir
#
# run piuparts on generated deb files
apt-get install -y --force-yes piuparts
piuparts /tmp/buildd/*.deb | egrep --color 'DEBUG|ERROR|PASS|FAIL'
```

#### <a href="" id="creacion_del_entorno_de_compilacion">Creación del entorno de compilación</a>

Se crea el sistema mínimo en el que se realizarán las compilaciones:

``` code
$ sudo cowbuilder --create
```

#### <a href="" id="su_uso">Su uso</a>

La manera más típica de usar este entorno es cuando tenemos el código fuente de un paquete y queremos generarlo para la distribución que hemos especificado en la variable `DISTRIBUTION` (en nuestro caso *jaunty*), comprobando que se genera bien en un sistema limpio y que no da errores ni de paquetería ni de instalación, actualizacion, etc.

Lo único que tenemos que hacer para generar el paquete y que se hagan todas estas pruebas es entrar en el directorio fuente del paquete y llamar a `pdebuild`, que es un «wrapper» del comando `debuild` con el que se generan paquetes, pero que lo llama dentro del entorno que hemos preparado anteriormente:

``` code
$ cd directorio/del/paquete/
$ pdebuild
```


