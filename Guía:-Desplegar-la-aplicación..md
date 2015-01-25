## Contenido 

* [Introducción](#introduccion)
* [Requerimientos](#requerimientos)
* [Preparando los archivos](#preparando-los-archivos)
* [Configuración de la base de datos y correo electrónico](#configuraci%C3%B3n-de-la-base-de-datos-y-correo-electr%C3%B3nico)
* [Restaurando archivos de contenido](#restaurando-archivos-de-contenido)
* [Instalando el proyecto en el servidor](instalando-el-proyecto-en-el-servidor)

## Introducción

Esta guía describe como desplegar (deploying) la aplicación en el servidor de producción. Se asume que se tiene acceso por **ssh** para poder ejecutar un comando de instalación incluido en el proyecto.

## Requerimientos

Primeramente, se debe tener instalados **git**, **bower** y **composer**. Ver la [Guía: Instalación de herramientas de desarrollo](https://github.com/pollin14/filmoteca/wiki/Gu%C3%ADa:-Instalaci%C3%B3n-de-herramientas-de-desarrollo).

Por otra parte el servidor donde se desplegará la página debe tener lo listado en [Requerimientos del sistema](https://github.com/pollin14/filmoteca/wiki/Requerimientos-del-sistema.)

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

## Configuración de la base de datos y correo electrónico

Hay que editar los siguientes archivos para configurar el acceso a la base de datos y el envío de correo electrónico. Estos dos archivos están bien auto-documentados.

La configuración de la base de datos se hace en el archivo `/app/config/database.php`
La configuración del correo electrónico se hace en el archivo `/app/config/mail.php`

## Restaurando archivos de contenido

Los archivos de los recursos (portadas de películas, pdf de catéleras, etc.) son almacenados en **/public/resources/** esta capeta debe ser copiada a su equivalencia en la carpeta *filmoteca* previamente creada.

## Subiendo los archivos

El último paso e subir todos los archivos de la carpeta filmoteca al servidor.

## Instalando el proyecto en el servidor

Solo basta subir todos los archivos de la carpeta *filmoteca* al servidor. Después de hacerlo, hay que entrar por *ssh*, ir a la carpeta *filmoteca* y correr el comando `php artisan filmoteca:install` y seguir las instrucciones en pantalla.

En este momento el proyecto esta listo para ser usado. Por otro lado, si se tenia un *respaldo* de datos capturados en la base de datos de alguna máquina este es el momento para restaurarlos. Es importante, solo copiar las tablas necesarias y no toda la base de datos, ya que se sobreescribira el usuario administrador y la tabla de migraciones. Tener cuidado.
