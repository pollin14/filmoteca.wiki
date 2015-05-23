## Introducción

Está es una guía para desplegar la aplicación en un servidor únicamente con php y mysql instalado. Se asume que se subió toda la carpeta del proyecto a una carpeta publica del servidor web.

## Instalación

* Entrar por *ssh* al servidor. Ejemplo: `ssh pollin14@192.168.1.254`
* Entrar *mysql*. Ejemplo: `mysql --user=nombre_del_usuario --password=contraseña_del_usuario`
* Crear la base de datos. Ejemplo: `create database nombre_de_la_base_de_datos;`
* Salir de mysql: `exit;`
* Correr las migraciones: `php artisan migrate`
* Restaurar la base de datos (solo datos, no estructura). Se puede usar *MySql Workbench*. Ver gúia [Configuración de Mysql Workbench para conectarse a una base de datos remota.](https://github.com/pollin14/filmoteca/wiki/Gu%C3%ADa:-Conectarse-a-la-base-de-datos-de-la-m%C3%A1quina-virtual-usando-MySQL-Workbench)
* Modificar el archivo `app/config/database.php` con el usuario, contraseña y nombre de base de datos correcto. [Archivo de configuración](https://github.com/pollin14/filmoteca/blob/master/app/config/database.php). *Nota*: este archivo se puede editar fuera del servidor y subirlos ya con los valores correctos.


Esto debería ser suficiente para que la aplicación funcione.

*Observación*: Los errores están deshabilitados para que nos muestren. Sin embargo son reportado en un archivo. Para verlos se puede usar el comando `cat app/storange/logs/laravel.log`.