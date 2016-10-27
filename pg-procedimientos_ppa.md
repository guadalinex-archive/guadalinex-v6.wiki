### <a href="" id="como_subir_paquetes_al_ppa_de_guadalinex">Cómo subir paquetes al PPA de Guadalinex</a>

Para subir un paquete al <a href="http://launchpad.net/~guadalinex-members/+archive/ppa" class="urlextern" title="http://launchpad.net/~guadalinex-members/+archive/ppa">PPA de Guadalinex</a> son necesarias varias cosas:

-   <a href="./pg:procedimientos_cuenta_launchpad" class="wikilink2" title="pg:procedimientos_cuenta_launchpad">Tener una cuenta en launchpad</a>

-   Formar parte del grupo <a href="http://launchpad.net/~guadalinex-members" class="urlextern" title="http://launchpad.net/~guadalinex-members">Guadalinex Mantainers</a>

-   <a href="http://www.guiasinformaticas.es/crear-una-llave-gpg" class="urlextern" title="http://www.guiasinformaticas.es/crear-una-llave-gpg">Tener una clave GPG</a>

-   <a href="./pg:procedimientos_registrar_clave_gpg_en_lp" class="wikilink2" title="pg:procedimientos_registrar_clave_gpg_en_lp">Tener añadida nuestra clave GPG a nuestra cuenta de Launchpad</a>

-   <a href="./pg:procedimientos_convertirse_en_ubuntero" class="wikilink2" title="pg:procedimientos_convertirse_en_ubuntero">Convertirse en ubuntero</a>

-   Instalarse el paquete *dput*

-   Tener el código fuente del paquete que queramos subir <img src="https://github.com/guadalinex-archive/guadalinex-v6/wiki/media/" alt=";-)" class="middle" />

#### <a href="" id="configurar_dput">Configurar dput</a>

Es necesario añadir la configuración del PPA al archivo de configuración de *dput* (*~/.dput.cf*). Debería contener algo como esto:

``` code
[guada-ppa]
fqdn = ppa.launchpad.net
method = ftp
incoming = ~guadalinex-members/ppa/ubuntu
login = anonymous
allow_unsigned_uploads = 0
```

#### <a href="" id="ejemplosubir_lemurae">Ejemplo: subir lemurae</a>

Veamos a ver el ejemplo del paquete *lemurae*. Los pasos que hay que seguir son los siguientes:

Vamos al directorio en donde tenemos el código fuente del paquete:

``` code
$ cd lemurae/trunk
```

Generamos el paquete fuente (no el binario), firmándolo:

``` code
$ debuild -S -sa -I.bzr
```

Esto nos pedirá que pongamos nuestra *frase de paso* para firmar con GPG el paquete. Si tuvieramos más de una clave o no coincidiera el correo que hemos puesto en el *debian/changelog* con el que está en nuestra clave GPG, puede que nos dé un error pidiéndonos que la expecifiquemos. Esto lo haríamos con el parámetro *-k*:

``` code
$ debuild -S -sa -I.bzr -k D61CFE1C
```

**D61CFE1C** es sólo de ejemplo. Aquí debes poner el identificador de tu clave GPG.

**Nota**: Aunque lo que subimos es el paquete fuente hay que probar bien la generación del paquete binario antes de subirlo al PPA. Lo mejor es hacerlo con pbuilder o cowdancer, para asegurarnos de que va a generarse bien el paquete en un sistema base de Ubuntu Jaunty.

Subimos el paquete fuente que se habrá generado en el directorio superior al que estamos:

``` code
$ dput guada-ppa ../lemurae_0.2.4_source.changes
```


