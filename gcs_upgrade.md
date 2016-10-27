#### <a href="" id="gcs_guadalinex_configuration_system">GCS (Guadalinex Configuration System)</a>

Los únicos cambios han sido:

-   Se ha añadido soporte para los siguientes campos del 'debian/control':

    -   *Replaces*

    -   *Provides*

Estos se usan al igual que por ejemplo para añadir *Depends*, añadiendo un fichero llamado 'replaces' o 'provides' al skel del paquete gcs.

-   Se ha corregido el que se puedan colocar enlaces relativos que no existan en el sistema. Explico: anteriormente, si colocabas en un paquete gcs un enlace simbólico en '/etc/skel', como por ejemplo, *Compartido → ../compartido*, gcs tenía un bug que no lo permitía al no existir realmente.

-   Se ha corregido otro bug añadiendo `dh_installdirs -A` a la plantilla del archivo `debian/rules`. El problema era que no se creaban los directorios del paquete antes de que se intentara copiar o enlazar en ellos archivos del propio paquete, por lo que no se podían copiar o enlazar en directorios nuevos.

-   Se han actualizado las plantillas para la generación de paquetes según la nueva `Debian Policy` (3.8.0).


