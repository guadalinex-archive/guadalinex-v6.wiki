 Descripción general 
====

El sistema de generación usado para esta versión de Guadalinex, no hay sido el mismo que usa Ubuntu como tradicionalmente se ha hecho.

En su lugar, se ha usado el sistema de generación de imágenes live de Debian: [live-helper](http:live.debian.net/manual/) ([aquí, breve documentación en español](http:www.esdebian.org/wiki/live-helper)).
Este sistema es mucho más "trazable" para modificarlo si hiciera falta si algo falla, ya que está compuesto por una serie de scripts perfectamente estructurados, nombrados y comentados.
Este sistema se describirá más en profundidad en [la sección dedicada a ello.](http:forja.guadalinex.org/webs/guadalinexv6/doku.php?id=image_builder_livehelper)

Por lo demás el *workflow* de generación es bastante parecido al de [Guadalinex V5](http:forja.guadalinex.org/webs/guadalinexv5/doku.php?id=sistema_de_generacion), solo por el hecho de que para V6, hemos usado bazaar como CVS y launchpad como forja principal de desarrollo, por lo tanto se ha añadido un paso.
Un diagrama de cómo se genera actualmente:

<img src="/guadalinex-archive/guadalinex-v6/wiki/media//gv6gensys.png" />

Por otro lado, para la construcción de paquetes, en vez de usar (los "pkgbuilders" lo usan) debuild a secas, se ha usado [pbuilder+cowdancer](http:forja.guadalinex.org/webs/guadalinexv6/doku.php?id=receta_cowdancer), que construirá los paquetes en un entorno "pristine", resolviendo las dependencias según las que el empaquetado Debian dice, con lo que si falla sabremos que algo no está bien, a diferencia de si lo hacemos en un sistema que puede que tuviera a priori alguna de las dependencias resueltas.
Para cambiar este comportamiento, se ha modificado el [buildbot usado para Gv5](http:forja.guadalinex.org/webs/guadalinexv5/doku.php?id=sistema_de_generacion#testsys). Lo veremos con más detalle [en la sección correspondiente](http:forja.guadalinex.org/webs/guadalinexv6/doku.php?id=integracion_continua_buildbot).

A rasgos generales estos son los cambios con respecto [al sistema completo de generación de Gv5](http:forja.guadalinex.org/webs/guadalinexv5/doku.php?id=sistema_de_generacion).
Los detalles específicos se verán en cada subsección.
