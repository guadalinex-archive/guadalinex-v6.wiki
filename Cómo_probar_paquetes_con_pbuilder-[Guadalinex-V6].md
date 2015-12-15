 Cómo probar paquetes con pbuilder 
===

Antes de subir un paquete al repositorio oficial o incluso al PPA de Guadalinex es necesario comprobar en que el paquete están bien defidas las dependencias de generación y que genera bien en un sistema mínimo (cómo aquellos que generan los paquetes de forma automática.

Para hacer estas comprobaciones sería conveniente configurarse el [entorno de compilación con pbuilder](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/receta_pbuilder|entorno_de_compilación_con_pbuilder-%5BGuadalinex-V6%5D) y desde el directorio del código fuente lanzar un:
<code bash>
 pdebuild
</code>

Es recomendable añadir el «hook» de *piuparts* que se menciona en el enlace anterior. Así comprobaremos, no sólo las dependencias de compilación, sino también las de instalación así como actualización del paquete y alguna cosa más.
