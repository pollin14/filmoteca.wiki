Para desplegar (*deploy* en inglés) la aplicación se debe ejecutar el siguiente comando desde la raíz del proyecto

```bash
php artisan filmoteca:deploy --branch=development --server-dir=/vagrant --server=192.168.1.12 --user=vagrant --env=prod
```

El significado de los parámetros es el siguiente:

**branch**: El nombre de la rama que se desea poner en producción.

**server-dir**: La ruta absoluta de la carpeta en el servidor donde se subirán los archivos.

**server**: Dirección IP del servidor.

**user**: Usuario del servidor.

**env**: Ambiente en el cual se desplegara el ambiente. (*staging* y *prod* pueden tener el valor `prod`)

Entonces el comando de ejemplo desplegara la aplicación en el servidor con IP **192.168.1.12** en la carpeta **/vagrant** usando el usuario **vagrant**. Mientras que la versión que desplegara sera la de la rama **development**.

### Notas 

1. Antes de subir los archivos, después del mensaje `Uploading...`, el comando solicitará la contraseña del servidor remoto.
* Puede tardar bastante la subida de los archivos. Mientras ésta operación se realiza no se mostrá ningún mensaje al usuario del progreso.
