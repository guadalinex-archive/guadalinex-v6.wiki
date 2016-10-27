<a href="" id="notas_de_instalacion_configuracion_uso">Notas de instalación/configuración/uso</a>
=================================================================================================

Crear entorno de construcción de paquetes fuera de los paths por defecto:

``` code
cowbuilder --create --distribution jaunty --basepath /var/gensys/cowbuilder/base-test.cow
```

Construir un paquete al *debuild style* usando pbuilder en el entorno cowdancer:

-   Establecer comportamiento por defecto de *pdebuild* para usar *cowbuilder*. En */etc/pbuilderrc* añadir al final:

``` code
# default use of cowbuilder for pdebuild
PDEBUILD_PBUILDER=cowbuilder
```

-   Construir:

``` code
pdebuild -- --basepath /var/gensys/cowbuilder/base-test.cow/
```


