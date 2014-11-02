Está es una traducción de la guía oficial de [Sass](http://sass-lang.com/guide). 

# Sass básico

## Pre-procesamiento

CSS por si solo puede ser divertido, sin embargo las hojas de estilos se van haciendo más grandes, más complejas, y más difíciles de mantener. Aquí es donde un pre-procesador puede ser útil. Sass te deja usa características que aun no existen en CSS como variables, anidamiento, *mixins*, herencia y otros excelentes dulces que hacen escribir CSS divertido otra vez.

Una vez que comiences a razonar "a la Sass", tomara tu archivo pre-procesado sass y lo guardará como un archivo CSS normal que puede usar en tu sitio web.

## Variables

Piensa en las variables como una forma para almacenar información que quieres re-utilizar a través  de toda tu hoja de estilos. Puedes almacenar cosas como colores, fuentes, o cualquier otro valor CSS que crear que querrás re-usar.

```sass
$font-stack:    Helvetica, sans-serif;
$primary-color: #333;

body {
  font: 100% $font-stack;
  color: $primary-color;
}
```

Cuando el Sass es procesado, toma las variables que definimos `$font-stack` y `$primary-color` y coloca CSS normal con los valores de las variables. Ésto puede ser extremadamente poderoso cuando trabajas con marcas de colores y se mantienen a través de todo el sitio.

```css
body {
  font: 100% Helvetica, sans-serif;
  color: #333;
}
```

