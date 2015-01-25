Los requerimientos del sistema son los siguientes:

* PHP >= 5.4
* MCrypt PHP Extensión
* JSON PHP Extensión
* MySql >=5.5

Opcionalmente podría ser necesario tener instalado un servidor de correo electrónico. Esto depende de los administradores del servidor.

El sistema fue probado en un ambiente Ubuntu 12.04 y con los paquetes listados en las primeras lineas del archivo 
[provisions.sh](https://github.com/pollin14/filmoteca/blob/master/provisions.sh)

Nota: El sistema fue probado y desarrollado usando *Apache 2.4.* * con el modulo **mod_write** habilitado. Sin embargo se puede utilizar cualquier otro servidor web, que permita usar *Pretty Urls*.