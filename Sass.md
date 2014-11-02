Para crear la hoja de estilos **filmoteca.css** a partir de los los archivos Sass (.scss) debemos, parados en el directorio del proyecto, correr el siguiente comando en la terminal.

```bash
sass --watch public/assets/sass:public/assets/css
```

Con ésto, sass estará observando cualquier cambio en los archivos `.scss` en el directorio **public/assets/sass** y generara el archivo **filmoteca.css** en **public/assets/css**.

Sass dejara de observar cambios en el directorio hasta que se cierre la terminal.