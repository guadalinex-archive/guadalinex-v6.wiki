 Crearse un entorno de trabajo con bazaar 
===

Supongamos que nuestro usuario (en nuestro equipo de trabajo) se llama *usuario* y que el directorio en donde queremos guardar nuestras ramas de Guadalinex y en donde trabajar es:
'~/Proyectos/guadalinex/''

 Creamos el directorio en el que queremos trabajar 
====

<code bash>
 mkdir -p ~/Proyectos/guadalinex
</code>

 Nos aseguramos de tener instalado los paquetes de bazaar 
====
<code bash>
 sudo apt-get install bzr bzrtools bzr-gtk bzr-svn
</code>

 Configuramos nuestra cuenta de launchpad 
====

<code bash>
 bzr launchpad-login
</code>

Te pedirá el usuario de Launchpad. Si has subido a Launchpad la clave pública ssh, con esto bastará para poder empezar a subir código.

 Editamos el archivo ''~/.bazaar/locations.conf'' 
====

Añadimos al archivo *locations.conf* lo siguiente:

 Si estamos detrás de un próxy 
=====

<code bash>
[/home/usuario/Proyectos/guadalinex]
push_location = bzr+ssh:*bazaar.launchpad.net/~guadalinex-members/
push_location:policy = appendpath
public_branch = bzr+ssh:*bazaar.launchpad.net/~guadalinex-members/ 
public_branch:policy = appendpath
</code>


 Si NO estamos detras de un próxy 
=====

Si tenemos una conección normal y no tenemos bloqueado el puerto del servicio *ssh* podemos usar una forma más sencilla:

<code bash>
[/home/usuario/Proyectos/guadalinex]
push_location = lp:~guadalinex-members
push_location:policy = appendpath
public_branch = lp:~guadalinex-members 
public_branch:policy = appendpath
</code>

Sustituye el usuario *usuario* del ejemplo por el usuario de tu máquina.

 Para importar la rama del proyecto en el que vas a trabajar 
===

Elije un proyecto en el que trabajar y create tu copia local. Supongamos que el proyecto elegido es [gru](http:launchpad.net/gru).

 Creamos el directorio en el que alojar las ramas 
====

Dentro de nuestro directorio de trabajo necesitaremos crear un directorio por cada proyecto en el que vayamos a trabajar y estos deben tener el mismo nombre que el proyecto en el Launchpad. En este caso el proyecto se llama **gru** (http:launchpad.net/gru).
<code bash>
 cd ~/Proyectos/guadalinex
 mkdir gru
</code>

Es importante tener en cuenta que este directorio no es donde guardaremos el código, sino las distintas ramas con el código

 Clonamos la rama desde launchpad 
====

Ahora nos bajaremos la rama principal del proyecto en el directorio que acabamos de crear para dicho proyecto:

<code bash>
 cd gru
 bzr branch lp:gru trunk 
</code>

Si estuviéramos detrás de un próxy y usamos un comando como *tsocks* para realizar conexiones a través del próxy:
<code>
 cd gru
 bzr branch bzr+ssh:*bazaar.launchpad.net/~guadalinex-members/gru/trunk
</code>

De esta forma tendremos el *trunk* o versión oficial de desarrollo en nuestra máquina y podremos comenzar a hacer ramas a partir de él y subir hacer cambios.

Ahora deberíamos tener un direcotrio ''~/Proyectos/guadalinex/gru/trunk'' que contendrá la rama principal del proyecto y sobre la que podremos trabajar.

 Clonar la rama en local para añadir una característica o corregir un error 
====

<code bash>
 cd ~/Proyectos/guadalinex/gru
 bzr branch trunk feature_superchula
</code>

Esa rama podemos publicarla en el proyecto *gru* en Launchpad haciendo:
<code bash>
 cd ~/Proyectos/guadalinex/gru/feature_superchula
 bzr push
</code>

Esto, gracias a lo que pusimos en el archivo *locations.conf*, creará automáticamente la rama en Launchpad y subira lo que tengamos en ella (código e histórico).

= Para crear una rama desde 0 para un proyecto registrado en Launchpad  
====

Antes de nada es importante comprobar que el proyecto está registrado en Launchpad y debemos conocer su nombre. El nombre es el que sale en la url de su página en Launchpad. Por ejemplo, en el caso del *Gru*, su página en Launchpad es http:launchpad.net/gru , luego su nombre de proyecto es **gru**.

Supongamos que acabamos de registrar un proyecto que se llama **foo** y vamos a crear una rama para él.

 Creamos el directorio en el que alojar las ramas 
====


Este paso es idéntico al del caso anterior. Necesitamos crear el directorio del proyecto antes de empezar a añadir ramas con código.

Dentro de nuestro directorio de trabajo necesitaremos crear un directorio por cada proyecto en el que vayamos a trabajar y estos deben tener el mismo nombre que el proyecto en el Launchpad. En este caso el proyecto se llama **foo** (http:launchpad.net/foo).
<code bash>
 cd ~/Proyectos/guadalinex
 mkdir foo
</code>

Es importante tener en cuenta que este directorio no es donde guardaremos el código, sino las distintas ramas con el código

 Creamos la rama trunk (o principal) 
====

Para crear un repositorio sólo necesitamos ejecutar el comando «bzr init» en un directorio o pasarle como parámetro un nombre (él ya se encargará de crear el directorio con ese nombre):
<code bash>
 cd foo
 bzr init trunk
</code>

Esto creará un repositorio en: ''~/Proyectos/guadalinex/foo/trunk''

Si tenemos intención de sincronizar esta rama de bazaar con un repositorio **subversion** en un futuro, que es el caso de los paquetes de Guadalinex, sería necesario pasarle un parámetro más al **bzr init**: **--rich-root-pack**. La forma de crear la rama sería igual que la mencionada antes, pero con ese parámetro:
<code bash>
 cd foo
 bzr init --rich-root-pack trunk
</code>


 Añadimos los archivos del código fuente 
====

<code bash>
 cd trunk
 vi primer_archivo.sh
 bzr add
 bzr ci -m "Mensaje del primer commit"
</code>

*bzr ci** es la manera de hacer lo que se llama un «commit», que viene a ser la manera de registrar en el histórico de la rama los cambios que vamos haciendo. Hasta que no hacemos un «commit», la rama de bazaar no se enterará de los cambios que hayamos hecho y no los subirá luego al launchpad cuando vayamos a hacer un **push**.
*Nota:** Evidentemente **primer_archivo.sh** es un archivo de ejemplo, ahí se copiarían archivos que tengamos ya o comenzaríamos a escribir desde 0, si no tenemos un código previo.
 Registramos y subimos la nueva rama 
====

Como aún no hemos registrado la rama ni subido nada, esto es lo que tendremos que hacer para que otros puedan clonarla, descargarla o simplemente ver el contenido.
Para eso usaremos el mismo comando de bazaar que para subir los cambios al Launchpad: **push**. Con este comando se suben los cambios de una rama y si no existe en Launchpad, la registra:
<code bash>
 cd ~/Proyectos/guadalinex/foo/trunk
 bzr push
</code>
