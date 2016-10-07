# Notas de instalación/configuración/uso 

Crear entorno de construcción de paquetes fuera de los paths por defecto:

``` bash
	cowbuilder --create --distribution jaunty --basepath /var/gensys/cowbuilder/base-test.cow
``` 

Construir un paquete al //debuild style// usando pbuilder en el entorno cowdancer:

* Establecer comportamiento por defecto de //pdebuild// para usar //cowbuilder//. En ///etc/pbuilderrc// añadir al final:
```bahs
	# default use of cowbuilder for pdebuild
	PDEBUILD_PBUILDER=cowbuilder
``` 
* Construir:
```bash
	pdebuild -- --basepath /var/gensys/cowbuilder/base-test.cow/
```


