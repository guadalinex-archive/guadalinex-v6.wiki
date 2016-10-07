# Cómo subir paquetes al PPA de Guadalinex

Para subir un paquete al [PPA de Guadalinex](http:*launchpad.net/~guadalinex-members/+archive/ppa) son necesarias varias cosas:
* [Tener una cuenta en launchpad](./procedimientos_ppa.md)
* Formar parte del grupo [Guadalinex Mantainers](http:*launchpad.net/~guadalinex-members)
* [Tener una clave GPG](http:*www.guiasinformaticas.es/crear-una-llave-gpg)
* Tener añadida nuestra clave GPG a nuestra cuenta de Launchpad
* Convertirse en ubuntero
* Instalarse el paquete *dput*
* Tener el código fuente del paquete que queramos subir ;-)

## Configurar dput 

Es necesario añadir la configuración del PPA al archivo de configuración de *dput* (*~/.dput.cf*). Debería contener algo como esto: 

```bash
[guada-ppa]
fqdn = ppa.launchpad.net
method = ftp
incoming = ~guadalinex-members/ppa/ubuntu
login = anonymous
allow_unsigned_uploads = 0
```


## Ejemplo: subir lemurae 

Veamos a ver el ejemplo del paquete *lemurae*. Los pasos que hay que seguir son los siguientes:

Vamos al directorio en donde tenemos el código fuente del paquete:

```bash
$ cd lemurae/trunk
```

Generamos el paquete fuente (no el binario), firmándolo:

```bash
$ debuild -S -sa -I.bzr
```

Esto nos pedirá que pongamos nuestra *frase de paso* para firmar con GPG el paquete.
Si tuvieramos más de una clave o no coincidiera el correo que hemos puesto en el *debian/changelog* con el que está en nuestra clave GPG, puede que nos dé un error pidiéndonos que la expecifiquemos. Esto lo haríamos con el parámetro *-k*: 

```bash
$ debuild -S -sa -I.bzr -k D61CFE1C
```

**D61CFE1C** es sólo de ejemplo. Aquí debes poner el identificador de tu clave GPG.

**Nota**: Aunque lo que subimos es el paquete fuente hay que probar bien la generación del paquete binario antes de subirlo al PPA. Lo mejor es hacerlo con pbuilder o cowdancer, para asegurarnos de que va a generarse bien el paquete en un sistema base de Ubuntu Jaunty.

Subimos el paquete fuente que se habrá generado en el directorio superior al que estamos:
```bash
$ dput guada-ppa ../lemurae_0.2.4_source.changes
```