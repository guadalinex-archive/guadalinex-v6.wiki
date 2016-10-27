### <a href="" id="crearse_un_entorno_de_trabajo_con_bazaar">Crearse un entorno de trabajo con bazaar</a>

Supongamos que nuestro usuario (en nuestro equipo de trabajo) se llama *usuario* y que el directorio en donde queremos guardar nuestras ramas de Guadalinex y en donde trabajar es: `~/Proyectos/guadalinex/`

#### <a href="" id="creamos_el_directorio_en_el_que_queremos_trabajar">Creamos el directorio en el que queremos trabajar</a>

``` code
$ mkdir -p ~/Proyectos/guadalinex
```

#### <a href="" id="nos_aseguramos_de_tener_instalado_los_paquetes_de_bazaar">Nos aseguramos de tener instalado los paquetes de bazaar</a>

``` code
$ sudo apt-get install bzr bzrtools bzr-gtk bzr-svn
```

#### <a href="" id="configuramos_nuestra_cuenta_de_launchpad">Configuramos nuestra cuenta de launchpad</a>

``` code
$ bzr launchpad-login
```

Te pedirá el usuario de Launchpad. Si has subido a Launchpad la clave pública ssh, con esto bastará para poder empezar a subir código.

#### <a href="" id="editamos_el_archivo_.bazaar_locations.conf">Editamos el archivo ''~/.bazaar/locations.conf''</a>

Añadimos al archivo *locations.conf* lo siguiente:

##### <a href="" id="si_estamos_detras_de_un_proxy">Si estamos detrás de un próxy</a>

``` code
[/home/usuario/Proyectos/guadalinex]
push_location = bzr+ssh://bazaar.launchpad.net/~guadalinex-members/
push_location:policy = appendpath
public_branch = bzr+ssh://bazaar.launchpad.net/~guadalinex-members/ 
public_branch:policy = appendpath
```

##### <a href="" id="si_no_estamos_detras_de_un_proxy">Si NO estamos detras de un próxy</a>

Si tenemos una conección normal y no tenemos bloqueado el puerto del servicio *ssh* podemos usar una forma más sencilla:

``` code
[/home/usuario/Proyectos/guadalinex]
push_location = lp:~guadalinex-members
push_location:policy = appendpath
public_branch = lp:~guadalinex-members 
public_branch:policy = appendpath
```

Sustituye el usuario *usuario* del ejemplo por el usuario de tu máquina.

### <a href="" id="para_importar_la_rama_del_proyecto_en_el_que_vas_a_trabajar">Para importar la rama del proyecto en el que vas a trabajar</a>

Elije un proyecto en el que trabajar y create tu copia local. Supongamos que el proyecto elegido es <a href="http://launchpad.net/gru" class="urlextern" title="http://launchpad.net/gru">gru</a>.

#### <a href="" id="creamos_el_directorio_en_el_que_alojar_las_ramas">Creamos el directorio en el que alojar las ramas</a>

Dentro de nuestro directorio de trabajo necesitaremos crear un directorio por cada proyecto en el que vayamos a trabajar y estos deben tener el mismo nombre que el proyecto en el Launchpad. En este caso el proyecto se llama **gru** (<a href="http://launchpad.net/gru" class="uri" class="urlextern" title="http://launchpad.net/gru">http://launchpad.net/gru</a>).

``` code
$ cd ~/Proyectos/guadalinex
$ mkdir gru
```

Es importante tener en cuenta que este directorio no es donde guardaremos el código, sino las distintas ramas con el código

#### <a href="" id="clonamos_la_rama_desde_launchpad">Clonamos la rama desde launchpad</a>

Ahora nos bajaremos la rama principal del proyecto en el directorio que acabamos de crear para dicho proyecto:

``` code
$ cd gru
$ bzr branch lp:gru trunk
```

Si estuviéramos detrás de un próxy y usamos un comando como *tsocks* para realizar conexiones a través del próxy:

``` code
$ cd gru
$ bzr branch bzr+ssh://bazaar.launchpad.net/~guadalinex-members/gru/trunk
```

De esta forma tendremos el *trunk* o versión oficial de desarrollo en nuestra máquina y podremos comenzar a hacer ramas a partir de él y subir hacer cambios.

Ahora deberíamos tener un direcotrio `~/Proyectos/guadalinex/gru/trunk` que contendrá la rama principal del proyecto y sobre la que podremos trabajar.

#### <a href="" id="clonar_la_rama_en_local_para_anadir_una_caracteristica_o_corregir_un_error">Clonar la rama en local para añadir una característica o corregir un error</a>

``` code
$ cd ~/Proyectos/guadalinex/gru
$ bzr branch trunk feature_superchula
```

Esa rama podemos publicarla en el proyecto *gru* en Launchpad haciendo:

``` code
$ cd ~/Proyectos/guadalinex/gru/feature_superchula
$ bzr push
```

Esto, gracias a lo que pusimos en el archivo *locations.conf*, creará automáticamente la rama en Launchpad y subira lo que tengamos en ella (código e histórico).

### <a href="" id="para_crear_una_rama_desde_0_para_un_proyecto_registrado_en_launchpad">Para crear una rama desde 0 para un proyecto registrado en Launchpad</a>

Antes de nada es importante comprobar que el proyecto está registrado en Launchpad y debemos conocer su nombre. El nombre es el que sale en la url de su página en Launchpad. Por ejemplo, en el caso del *Gru*, su página en Launchpad es <a href="http://launchpad.net/gru" class="uri" class="urlextern" title="http://launchpad.net/gru">http://launchpad.net/gru</a> , luego su nombre de proyecto es **gru**.

Supongamos que acabamos de registrar un proyecto que se llama **foo** y vamos a crear una rama para él.

#### <a href="" id="creamos_el_directorio_en_el_que_alojar_las_ramas1">Creamos el directorio en el que alojar las ramas</a>

Este paso es idéntico al del caso anterior. Necesitamos crear el directorio del proyecto antes de empezar a añadir ramas con código.

Dentro de nuestro directorio de trabajo necesitaremos crear un directorio por cada proyecto en el que vayamos a trabajar y estos deben tener el mismo nombre que el proyecto en el Launchpad. En este caso el proyecto se llama **foo** (<a href="http://launchpad.net/foo" class="uri" class="urlextern" title="http://launchpad.net/foo">http://launchpad.net/foo</a>).

``` code
$ cd ~/Proyectos/guadalinex
$ mkdir foo
```

Es importante tener en cuenta que este directorio no es donde guardaremos el código, sino las distintas ramas con el código

#### <a href="" id="creamos_la_rama_trunk_o_principal">Creamos la rama trunk (o principal)</a>

Para crear un repositorio sólo necesitamos ejecutar el comando «bzr init» en un directorio o pasarle como parámetro un nombre (él ya se encargará de crear el directorio con ese nombre):

``` code
$ cd foo
$ bzr init trunk
```

Esto creará un repositorio en: `~/Proyectos/guadalinex/foo/trunk`

Si tenemos intención de sincronizar esta rama de bazaar con un repositorio **subversion** en un futuro, que es el caso de los paquetes de Guadalinex, sería necesario pasarle un parámetro más al **bzr init**: **–rich-root-pack**. La forma de crear la rama sería igual que la mencionada antes, pero con ese parámetro:

``` code
$ cd foo
$ bzr init --rich-root-pack trunk
```

#### <a href="" id="anadimos_los_archivos_del_codigo_fuente">Añadimos los archivos del código fuente</a>

``` code
$ cd trunk
$ vi primer_archivo.sh
$ bzr add
$ bzr ci -m "Mensaje del primer commit"
```

**bzr ci** es la manera de hacer lo que se llama un «commit», que viene a ser la manera de registrar en el histórico de la rama los cambios que vamos haciendo. Hasta que no hacemos un «commit», la rama de bazaar no se enterará de los cambios que hayamos hecho y no los subirá luego al launchpad cuando vayamos a hacer un **push**.

**Nota:** Evidentemente **primer\_archivo.sh** es un archivo de ejemplo, ahí se copiarían archivos que tengamos ya o comenzaríamos a escribir desde 0, si no tenemos un código previo.

#### <a href="" id="registramos_y_subimos_la_nueva_rama">Registramos y subimos la nueva rama</a>

Como aún no hemos registrado la rama ni subido nada, esto es lo que tendremos que hacer para que otros puedan clonarla, descargarla o simplemente ver el contenido. Para eso usaremos el mismo comando de bazaar que para subir los cambios al Launchpad: **push**. Con este comando se suben los cambios de una rama y si no existe en Launchpad, la registra:

``` code
$ cd ~/Proyectos/guadalinex/foo/trunk
$ bzr push
```


