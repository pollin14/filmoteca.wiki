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

Primeramente, se debe tener instalados **git**, **bower** y **composer**. Ver la [Guía: Instalación de herramientas de desarrollo](https://github.com/pollin14/filmoteca/wiki/Gu%C3%ADa:-Instalaci%C3%B3n-de-herramientas-de-desarrollo). Sí no es posible instalar estas herramientas ir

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

Ahora hay que subir todos los archivos que se encuentran dentro de la carpeta filmoteca a la carpeta correspondiente en el servidor.

## Instalando el proyecto en el servidor

Entrar a la carpeta donde se subierón los archivos. Sí **bower**, **composer** y **git** estan instalados en el servidor `php artisan filmoteca:install`. Este comando pedira unos cuantos datos. Entre ellos el usuario y contraseña del administrador del sitio.

Sí los programas anteriores no estan instalados en el servidor, se tiene que correr los siguientes comandos uno tras otro en la carpeta del sitio. En el segundo comando se deben sustituir el `username`, `password` e `email` por los datos verdaderos.

```bash
php artisan syntara:install

php artisan create:user username=nombre_del_administrador password=contraseña_del_administrador email=correo_del_aministrador group=admin

php artisan migrate

```

## Cargando base de datos

Si se tiene un *respaldo* de datos capturados en la base de datos de alguna máquina este es el momento para restaurarlos. Es importante, solo copiar las tablas necesarias y no toda la base de datos, ya que se sobreescribira el usuario administrador y la tabla de migraciones. Tener cuidado.
