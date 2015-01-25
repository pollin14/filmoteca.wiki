* [Requerimientos](#requerimientos)
* [Preparando los archivos](#preparando-los-archivos)
* [Configuración de la base de datos y correo electrónico](#configuración-de-la-base-de-datos-y-correo-electrónico)

Esta guía describe como desplegar (deploying) la aplicación en el servidor de producción. Se asume que se tiene acceso por **ssh** para poder ejecutar un comando de instalación incluido en el proyecto.

## Requerimientos

Primeramente, se debe tener instalados **git**, **bower** y **composer**. Ver la [Guía: Instalación de herramientas de desarrollo](https://github.com/pollin14/filmoteca/wiki/Gu%C3%ADa:-Instalaci%C3%B3n-de-herramientas-de-desarrollo).

## Preparando los archivos

Ahora, debemos de seguir los siguientes pasos para tener todo lo necesario para subir al servidor de producción.

1. Clonar el proyecto:
  
  ```bash
  git clone https://github.com/pollin14/filmoteca.git
  ```
* Entrar a la carpeta *filmoteca*

  ```bash
  cd filmoteca
  ```
* Correr *composer* y *bower* para instalar las dependencias del proyecto.

  ```bash
  composer install && bower install
  ```
* Los recursos del sitio (portadas de película, pdf's de cartelera, etc) se guardan en **/public/resources/** la cual no es versionada. Por lo cual sí ya se tiene datos en alguna máquina de pruebas, este es momento de copiarla desde la máquina de pruebas a esta ubicación.

* Subir toda la carpeta **filmoteca** al servidor de producción.

* Entrar por *ssh* y ejecutar el comando `php artisan filmoteca:install` y seguir las instrucciones en pantalla.

## Configuración de la base de datos y correo electrónico

La configuración de la base de datos se hace en el archivo `/app/config/database.php`
La configuración del correo electrónico se hace en el archivo `/app/config/mail.php`