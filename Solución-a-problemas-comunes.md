Por lo general cuando se bajan cambios en el almacén, hay que correr alguno o varios de los comandos listados abajo para solucionar algunos problemas comunes. En general, cuando se realiza una actualización del almacén local (se hace un `pull` para bajar nuevos cambios) se podrían estar bajando nuevas migraciones o dependencias de nuevos paquetes. 

Por ejemplo, alguien pudo agregar un *plug-in* de *jQuery* para agregar un carrusel. Pero además, creo una migración para crear una tabla que guarda las imágenes del carrusel. Así que *firebug* o nuestra *consola* del navegador nos lanzara un error de que no encontró un *plug-in*. Para solucionarlo, debemos correr en la carpeta **public** de nuestro proyecto el comando `bower udpate` para que actualice y descargue paquetes JavaScript nuevos.

Ahora, PHP nos dira que no puede encontrar una tabla. Para solucionarlo debemos correr el comando `php artisan migrate` en la carpeta de proyecto.

Un resumen de los comandos más comunes y una breve descripción del problema que resueven se lista abajo.

* `composer dump-autoload` Registra archivos nuevos. Resuelve: archivos no encontrados (**Not found**).
* `php artisan migrate` Actualiza la base de datos. Resuelve: ausencia de tablas o columnas de la base de datos.
* `composer update` Actualiza y descarga paquetes nuevos de PHP. Resuelve: archivos no encontrado.
* `bower update` Actualiza y descarga paquetes de JavaScript. Resuelve: archivos no encontrados (errores en **firebug**)
* `sass --watch public/assets/sass:public/assets/css` crea la hoja de estilos **filmoteca.css**. Resuelve: problemas de estilos.

**Nota** : No importa sí los comandos anteriores son ejecutados o en la máquina virtual o en la máquina real, excepto `php artisan migrate`. El cual debe ser ejecutado en la máquina virtual.