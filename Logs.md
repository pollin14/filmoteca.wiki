# Registro de logs.

Cuando ocurre un error en la aplicación es registrado en el archivo **app/storage/logs/laravel-YYY-MM-DD.log** donde **YYYY-MM-DD** es la fecha cuando ocurrió el error. Por ejemplo, sí hoy es 13 de septiembre del 2015 y ocurrió algún error, se podrán consultar detalles de este en el archivo **app/storange/logs/laravel-2015-0913.log**.

# Tips

La forma más rápida para consultar los últimos errores de la aplicación es, ir a la carpeta de logs (**app/storage/logs**) y correr el comando `tail *.log` para ver el ultimo contenido de todos los logs. Donde el asterico (\*) funciona como comodín.

Se puede hacer lo mismo pero únicamente de los archivos del mes actual. Por ejemplo `tail laravel-2015-09*.log`. También es posible consultar únicamente los del día actual.Por ejemplo, `tail laravel-2015-09-13.log`.