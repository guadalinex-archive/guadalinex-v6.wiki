#### <a href="" id="cambios_a_destacar_de_los_paquetes_gcs">Cambios a destacar de los paquetes GCS</a>

-   guadalinex-desktop-conf:

    -   /etc/xdg/menus/applications.menu → Establece los layout

    -   /usr/share/desktop-directories/Utility-Accessibility.directory → Para mostrar el directorio en “Aplicaciones”, puesto que en Ubuntu se decidió mover esto a Sistema/Preferencias

    -   /etc/xdg/menus/\[settings|applications\]-merged → En vez de tocar los layout a pelo, se ha jugado con estos directorios cuyos ficheros de menu son parseados e incluidos.

    -   /usr/share/desktop-directories/guadalinex-help.directory → Antiguamente, esto había que hardcodearlo en gnome-panel

#### <a href="" id="cambios_en_otros_paquetes">Cambios en otros paquetes</a>

-   usplash-theme-guadalinex: está basado en la que era última versión de usplash-theme hasta el momento. Esta versión, toma 3 imagenes base que redimensionará a diferentes resoluciones (definidas en el source).

    -   /usr/share/gconf/defaults/ → Se tocan diferentes comportamientos

-   guadalinex-minimal-conf:

    -   install\_scripts/pos/add\_groups\_to\_adduserconf → Se ha cambiado la opción de envolver el '/usr/bin/adduser', por configurarlo.

-   guadalinex-first-start: se ha disgregado de guadalinex-artwork

-   guadalinex-user-manual: está totalmente renovado, ya no es un export de la guadapedia, si no de las páginas de este wiki.


