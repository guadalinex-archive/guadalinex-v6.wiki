### <a href="" id="versiones_y_nombres_de_paquetes">Versiones y nombres de paquetes</a>

| Descripción                                             | Paquete de ejemplo  | Upstream version | Ubuntu version | Guadalinex version | Versión de ejemplo                        | Comando para editar el changelog     |
|---------------------------------------------------------|---------------------|------------------|----------------|--------------------|-------------------------------------------|--------------------------------------|
| Paquete de Guadalinex                                   | lemurae             | 0.2.4            | 0              | guada1             | lemurae-**0.2.4-0guada1**                 | **dch –distributor guada -D jaunty** |
| Paquete empaquetado para Guadalinex                     | gedit-plugin-tloleo | 2.16.1           | 0              | guada1             | gedit-plugin-tloleo-**2.16.1-0guada1**    | **dch –distributor guada -D jaunty** |
| Paquete nativo de Ubuntu, pero modificado en Guadalinex | casper              | 1.157            | -              | guada1             | casper-**1.157guada1**                    | **dch –distributor guada -D jaunty** |
| Paquete modificado por Ubuntu y por Guadalinex          | opensc              | 0.11.4           | 5ubuntu1       | guada1             | opensc-**0.11.4-5ubuntu1guada1**          | **dch –distributor guada -D jaunty** |
| Paquete de una versión superior de Ubuntu (*backport*)  | openoffice.org      | 3.0.1            | 4ubuntu3       | -                  | openoffice.org-**3.0.1-4ubuntu3~jaunty1** | **dch -U -l ~jaunty**                |


