 Documentación de desarrollo 
=

Información útil para el desarrollo de **Guadalinex v6.**



 Recursos 
==

 * [Lista de correo] (http:forja.guadalinex.org/repositorio/mailman/listinfo/forja.guadalinexv6-distro)
 * Código:
   * [Subversion](http:forja.guadalinex.org/guadalinexv6/). El subversion de la forja se mantiene para facilitar al sistema de generación la obtención del código en un único punto y para mantener la interfaz que los antiguos usuarios de la forja conocían. En la forja se reflejarán las últimas versiones estables de los desarrollos.
   * [Bazaar](https://code.launchpad.net/~guadalinex-members). A partir de ahora el código de desarrollo se llevará con el sistema de control de versiones distribuido [Bazaar](http:bazaar-vcs.org). 
 * [Launchpad](http:launchpad.net/guadalinex). Se ha creado la distribución **Guadalinex** en Launchpad para poder llevar un seguimiento más completo de la evolucion de sus distintas partes y del conjunto. Además esto servirá para tener más visibilidad dentro de la comunidad Ubuntu e integrar mejor las mejoras que ofrece **Guadalinex** a Ubuntu (y viceversa), gracias a la integración de la plataforma.
   * [Equipo de Guadalinex en Launchpad](https://launchpad.net/~guadalinex-members). Para poder contribuir directamente en **Guadalinex** es necesario darse de alta en este grupo.

 Herramientas 
==

 * [Sistema de generación](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/sistema_de_generacion|Sistema_de_generación-%5BGuadalinex-V6%5D)
   * [Integración continua: Cambios en BuildBot respecto a V5](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/integracion_continua_buildbot|Integración_continua:_Cambios_en_BuildBot_respecto_a_V5-%5BGuadalinex-V6%5D)
   * [Construcción de imágenes live: live-helper](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/image_builder_livehelper|Construcción_de_imágenes_live:_live-helper-%5BGuadalinex-V6%5D)
   * [Guadalinex Configuration System: novedades](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/gcs_upgrade|Guadalinex_Configuration_System:_novedades-%5BGuadalinex-V6%5D)
   * [Procedimiento de sincronización con una distribución en desarrollo](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/sync_procedure|Procedimiento_de_sincronización_con_una_distribución_en_desarrollo-%5BGuadalinex-V6%5D)
 * [Bazaar](http:bazaar-vcs.org/)
 * [Subversion](http:subversion.tigris.org/)
 * [Launchpad](http:launchpad.net/~guadalinex-members):
   * [Proyectos de Guadalinex](http:launchpad.net/~guadalinex-members/+related-software)
   * [Código](http:code.launchpad.net/~guadalinex-members)
   * [Errores](http:bugs.launchpad.net/~guadalinex-members)
   * [Especificaciones](http:blueprints.launchpad.net/~guadalinex-members)
   * [Traducciones](http:translations.launchpad.net/~guadalinex-members)
   * [Preguntas y respuestas](http:answers.launchpad.net/~guadalinex-members)






 Procedimientos 
==

 * [Versiones y nombres de paquetes](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Versiones_y_nombres_de_paquetes-%5BGuadalinex-V6%5D)
 * [Debian policy y copyright](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Debian_policy_y_copyright-%5BGuadalinex-V6%5D)
 * [Cómo crearse una cuenta en Launchpad](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Cómo_crearse_una_cuenta_en_Launchpad-%5BGuadalinex-V6%5D)
 * [Cómo clonar una rama y proponer cambios](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Cómo clonar_una_rama_y_proponer_cambios-%5BGuadalinex-V6%5D)
 * [Cómo registrar la clave gpg en Launchpad](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Cómo_registrar_la_clave_gpg_en_Launchpad-%5BGuadalinex-V6%5D)
 * [Convertirse en ubuntero](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Convertirse_en_ubuntero-%5BGuadalinex-V6%5D)
 * [Cómo probar paquetes con pbuilder](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Cómo_probar_paquetes_con_pbuilder-%5BGuadalinex-V6%5D)
 * [Cómo subir paquetes al PPA de Guadalinex](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/Cómo_subir_paquetes_al_PPA_de_Guadalinex-%5BGuadalinex-V6%5D)




 Recetas 
==

 * [Crearse un entorno de trabajo con bazaar](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/receta_entorno_de_trabajo_con_bazaar|Crearse_un_entorno_de_trabajo_con_bazaar-%5BGuadalinex-V6%5D)
 * [Crear un entorno de compilación de paquetes](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/receta_pbuilder|Crear_un_entorno_de_compilación_de_paquetes-%5BGuadalinex-V6%5D)
 * [Crear un entorno de compilación con cowdancer/cowbuilder](https://github.com/junta-de-andalucia/Guadalinex-V6/wiki/receta_cowdancer|Crear_un_entorno_de_compilación_con_cowdancer/cowbuilder-%5BGuadalinex-V6%5D)




 Recursos 
==

 Bazaar 
 =

 * [Bazaar en 5 minutos](http://doc.bazaar-vcs.org/latest/es/mini-tutorial/index.html)
 * [Guía de usuario de Bazaar (en inglés)](http://doc.bazaar-vcs.org/bzr.dev/en/user-guide/index.html)
 * [Formas de trabajar con Bazaar](http:www.chuidiang.com/chuwiki/index.php?title=Formas_de_trabajo_con_Bazaar) (Visión general de cómo trabajar con Bazaar)
 * [Cómo mantener páquetes con Bazaar](https://wiki.ubuntu.com/BzrMaintainerHowto)
 * [Cómo colaborar con un paquete mantenido en Bazaar](https://wiki.ubuntu.com/BzrContributorHowto)
 * [Cómo arreglar un bug en Ubuntu con Bazaar](http://jameswestby.net/weblog/ubuntu/07-fixing-an-ubuntu-bug-with-bazaar.html)

 Launchpad 
====

 * [Crearse una cuenta en Launchpad (en inglés)] (https://help.launchpad.net/YourAccount)
 * [Importar la clave pública ssh en la cuenta de Launchpad para poder subir código (en inglés)](https://help.launchpad.net/YourAccount/CreatingAnSSHKeyPair)
 * [REVU - Herremienta de revisión de paquetes](https://wiki.ubuntu.com/MOTU/Packages/REVU). Esta herramienta de usará para subir aquellos paquetes de Guadalinex que no existan en Ubuntu.
 * [Proceso de esponsorización](https://wiki.ubuntu.com/SponsorshipProcess). Mediante este proceso se subirán parches, revisiones y actualizaciones de paquetes que ya existen en Ubuntu.
 * [Cómo crear un repositorio personal de paquetes y subir paquetes (en inglés)](https://help.launchpad.net/Packaging/PPA)
 * [Referencias a información interesante y/o útil sobre Ubuntu] (http://delicious.com/juanje/ubuntu)
 * [Referencias a información interesante y/o útil sobre Launchpad] (http://delicious.com/juanje/launchpad)

 Empaquetado 
====

 * [Herramientas, configuración del entorno de trabajo y nociones básicas de creación de paquetes](https://wiki.ubuntu.com/PackagingGuide/HandsOn)
 * [Guía de empaquetado] (https://wiki.ubuntu.com/PackagingGuide)
 * [Recetas sobre empaquetado](https://wiki.ubuntu.com/PackagingGuide/Recipes)
 * [Cómo usar Pbuilder](https://wiki.ubuntu.com/PbuilderHowto)
 * [Buenas prácticas a la hora de empaquetas software](http://www.debian.org/doc/manuals/developers-reference/best-pkging-practices.html)
 * [Política de cambios del campo mantenedor en Ubuntu respecto a Debian](https://wiki.ubuntu.com/DebianMaintainerField)
 * [Criterios para la inclusión de un paquete nuevo en Ubuntu](https://wiki.ubuntu.com/UbuntuDevelopment/CodeReviews#Guideline%20Criteria%20for%20New%20Package%20Inclusion)
 * [Sistemas de parches para paquetes](https://wiki.ubuntu.com/PackagingGuide/PatchSystems)
 * [Nueva política de empaquetado de paquetes Python](http://wiki.debian.org/DebianPython/NewPolicy)

 Vídeos 
====
 * [Vídeos sobre cómo crear, actualizar y parchear paquetes](https://wiki.ubuntu.com/MOTU/Videos)
