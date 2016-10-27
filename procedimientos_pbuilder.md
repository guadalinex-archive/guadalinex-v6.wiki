### <a href="" id="como_probar_paquetes_con_pbuilder">Cómo probar paquetes con pbuilder</a>

Antes de subir un paquete al repositorio oficial o incluso al PPA de Guadalinex es necesario comprobar en que el paquete están bien defidas las dependencias de generación y que genera bien en un sistema mínimo (cómo aquellos que generan los paquetes de forma automática.

Para hacer estas comprobaciones sería conveniente configurarse el <a href="./receta_pbuilder" class="wikilink1" title="receta_pbuilder">entorno de compilación con pbuilder</a> y desde el directorio del código fuente lanzar un:

``` code
$ pdebuild
```

Es recomendable añadir el «hook» de *piuparts* que se menciona en el enlace anterior. Así comprobaremos, no sólo las dependencias de compilación, sino también las de instalación así como actualización del paquete y alguna cosa más.


