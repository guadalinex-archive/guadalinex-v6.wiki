<a href="" id="debian_policy_y_copyright">Debian policy y copyright</a>
-----------------------------------------------------------------------

### <a href="" id="archivo_debian_control">Archivo debian/control</a>

Ejemplo de un paquete nativo de guadalinex:

``` code
Source: gru
Section: utils
Priority: optional
Maintainer: Guadalinex Team <packmaster EN guadalinex PUNTO org>
Uploaders: Juanje Ojeda Croissier <jojeda EN emergya PUNTO es>,
           Roberto C. Morano <rcmorano EN emergya PUNTO es>
Build-Depends: cdbs (>= 0.4.49), debhelper (>= 7), python-all-dev (>= 2.6)
Build-Depends-Indep: python-central (>= 0.5)
XS-Python-Version: >= 2.6
Standards-Version: 3.8.0
Homepage: http://launchpad.net/gru
Vcs-Browser: http://bazaar.launchpad.net/~guadalinex-members/gru/trunk/changes
Vcs-Bzr: http://bazaar.launchpad.net/~guadalinex-members/gru/trunk



Package: gru
Architecture: all
Depends: ${python:Depends}, zenity, python, grub, gksu
XB-Python-Version: ${python:Versions}
Description: The Grub Recovery Utility
 A Python utility for recovering grub from Guadalinex V6 live cd.
```

#### <a href="" id="campos_que_hay_que_tener_en_cuenta">Campos que hay que tener en cuenta</a>

##### <a href="" id="el_mantenedor">El mantenedor</a>

``` code
Maintainer: Guadalinex Team <packmaster EN guadalinex PUNTO org>
```

Se pondrá siempre **Guadalinex Team &lt;packmaster EN guadalinex PUNTO org&gt;**. El correo que aparece será un correo que llegará a cualquiera de los mantenedores de Guadalinex (al grupo *Guadalinex mantainers* en Launchpad).

##### <a href="" id="los_que_pueden_modificar_el_paquete">Los que pueden modificar el paquete</a>

``` code
Uploaders: Juanje Ojeda Croissier <jojeda EN emergya PUNTO es>,
           Roberto C. Morano <rcmorano EN emergya PUNTO es>
```

En ese campo se listarán (puede ponerse más de uno) todas aquellas personas que vayan a realizar cambios en la paquetería y reflejar dichos cambios en el archivo `debian/changelog`.

##### <a href="" id="pagina_del_proyecto">Página del proyecto</a>

Salvo que exista otra página del proyecto se pondrá la de Launchpad:

``` code
Homepage: http://launchpad.net/gru
```

##### <a href="" id="donde_obtener_el_codigo_fuente">Dónde obtener el código fuente</a>

También se añadirán los campos que indican dónde se puede ver el código fuente (desde el navegador):

``` code
Vcs-Browser: http://bazaar.launchpad.net/~guadalinex-members/gru/trunk/changes
```

Y de dónde se puede descargar:

``` code
Vcs-Bzr: http://bazaar.launchpad.net/~guadalinex-members/gru/trunk
```

Se pondrán las ramas principales de bazaar alojadas en launchpad.

#### <a href="" id="si_el_paquete_no_es_nativo_de_guadalinex_o_es_heredado">Si el paquete no es nativo de Guadalinex o es heredado</a>

En ese caso habrá ya una persona en el campo *mantenedor* (*Mantainter*). Lo que habrá que hacer es poner esa persona como el mantenedor original y a la *Junta de Andalucía* como *mantenedora*.

Por ejemplo, si en un paquete tenemos:

``` code
Maintainer: Juanito Desarrollador <juanito EN devel PUNTO org>
```

Se cambiaría añadiendo el nuevo campo *Original-Maintainer*:

``` code
XSBC-Original-Maintainer: Juanito Desarrollador <juanito EN devel PUNTO org>
Maintainer: Guadalinex Team <packmaster EN guadalinex PUNTO org>
```

### <a href="" id="archivo_debian_compat">Archivo debian/compat</a>

El archivo `debian/compat` indica la versión de debhelper, así que su contenido será:

``` code
7
```

### <a href="" id="archivo_debian_copyright">Archivo debian/copyright</a>

El archivo `debian/copyright` es un archivo importante en el que se indica quien o quienes son los autores de las distintas partes del código empaquetado y del paquete en sí mismo, así como la licencia con la que se distribuye y a quién pertenece el copyright del código fuente empaquetado (que no siempre coincide con el autor del mismo).

Este es un ejemplo de un paquete creado (tanto el software como el paquete debian) por Gumersindo Coronel para Guadalinex, por encargo de la Junta de Andalucía. La mayoría de nuestros paquetes (los de Guadalinex) deberían tener características similares y por tanto su archivo de copyright debería ser casi idéntico, cambiando sólamente los nombres de los autores, las fechas y el lugar desde donde fué bajado el software empaquetado.

``` code
This package was debianized by Gumersindo Coronel Pérez <goomerko AT gmail DOT com> on
Mon, 14 Nov 2005 17:47:49 +0100.

It was downloaded from http://forja.guadalinex.org/guadalinexv6/apps/lemurae

Upstream Author:

    Gumersindo Coronel Pérez <goomerko AT gmail DOT com>

Copyright:

    Copyright (C) 2008-2009 by Guadalinex Team <packmaster AT guadalinex DOT org>

License:
   This package is free software; you can redistribute it and/or modify
   it under the terms of the GNU General Public License as published by
   the Free Software Foundation; either version 2 of the License, or
   (at your option) any later version.

   This package is distributed in the hope that it will be useful,
   but WITHOUT ANY WARRANTY; without even the implied warranty of
   MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
   GNU General Public License for more details.

   You should have received a copy of the GNU General Public License
   along with this package; if not, write to the Free Software
   Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA  02110-1301 USA

On Debian systems, the complete text of the GNU General
Public License can be found in `/usr/share/common-licenses/GPL-2'.
```

### <a href="" id="nota">NOTA</a>

Recuerdo que las direcciones de correo deben ser reales y en su forma normal, aquí se han cambiado añadiento espacios y cosas como «AT» en vez de «@» o «DOT» en vez del punto, para evitar el spam.


