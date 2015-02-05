Los requerimientos del sistema son los siguientes:

* PHP >= 5.4
* MCrypt PHP Extensión
* JSON PHP Extensión
* MySql >=5.5

Opcionalmente podría ser necesario tener instalado un servidor de correo electrónico. Esto depende de los administradores del servidor.

El sistema fue desarrollado en una máquina virtual con Ubuntu 12.04. Todos los detalles de instalación y configuración estan el archivo.
[provisions.sh](https://github.com/pollin14/filmoteca/blob/development/provisions.sh). Este archivo lista excatamente el ambiente de pruebas que se uso para desarrollar la aplicación.

Nota: El sistema fue probado y desarrollado usando *Apache 2.4.* * con el modulo **mod_write** habilitado. Sin embargo se puede utilizar cualquier otro servidor web, que permita usar *Pretty Urls*.