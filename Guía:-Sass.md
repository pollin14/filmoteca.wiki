Está es una traducción de la guía oficial de [Sass](http://sass-lang.com/guide). 

Contenido


+ <a href="#pre-procesamiento">Pre-procesamiento</a>
+ <a href="#variables">Variables</a>
+ <a href="#anidación">Anidación</a>
+ <a href="#parciales">Parciales</a>
+ <a href="#import">Import</a>
+ <a href="#mixins">Mixins</a>

# Sass básico

## Pre-procesamiento

CSS por si solo puede ser divertido, sin embargo las hojas de estilos se van haciendo más grandes, más complejas, y más difíciles de mantener. Aquí es donde un pre-procesador puede ser útil. Sass te deja usar características que aún no existen en CSS como variables, anidamiento, *mixins*, herencia y otros excelentes dulces que hacen escribir CSS divertido otra vez.

Una vez que comiences a razonar "a la Sass", tomarás tu archivo pre-procesado sass y lo guardarás como un archivo CSS normal que puedes usar en tu sitio web.

## <span id="variables">Variables</span>

Piensa en las variables como una forma para almacenar información que quieres re-utilizar a través de toda tu hoja de estilos. Puedes almacenar cosas como colores, fuentes, o cualquier otro valor CSS que creas que querrás re-usar.

```scss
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

## Anidación

Cuando se escribe HTML probablemente has notado que tiene una jerarquía clara y visual. CSS, por otro lado, no la tiene.

Sass te deja añadir tus selectores CSS en una forma que permite la misma visualización jerárquica que tu HTML. Estar consciente que un **exceso de reglas anidadas** resultará en un sobre-calificado CSS que podría llevar a un difícil mantenimiento y generalmente es considerado una mala practica.

**Nota:** Como regla no escrita, no se deben de tener más de 4 niveles de anidacion. Sin embargo, en ocasiones no es posible evitarlo.

Con esto en mente, aquí esta un ejemplo de algunos típicos estilos para la navegación de un sitio.

```scss
nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }

  a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
  }
}
```
Notarás que los selectores `ul`, `li` y `a` están anidados dentro del selector `nav`. Esta es una gran forma de organizar tu CSS y hacerlo más fácil de leer. Cuando generas el css, conseguirás algo como esto:

```css

nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
}

nav li {
  display: inline-block;
}

nav a {
  display: block;
  padding: 6px 12px;
  text-decoration: none;
}
```

## Parciales 

Puedes crear archivos parciales de Sass que contengan pequeños trozos de CSS que puedes incluir en otros archivos Sass. Esta es una gran forma de modularizar tu CSS y ayuda a conservar las cosas fáciles para mantener. Un parcial es simplemente un archivo Sass prefijado con un guión bajo. Podrías llamarlo algo como `_partial.scss`. El guión bajo le permite saber a Sass que este archivo es solo un archivo parcial y que no debe ser generado un archivo CSS para él. Los archivos parciales de Sass son usados con la directiva `@import`.

## Import

CSS tiene una opción *import* que te deja dividir tu CSS en porciones más pequeñas y mantenibles. El único inconveniente es que cada ves que usa `@import` en CSS éste crea otra solicitud HTTP. Sass esta construido sobre la punta del actual CSS `@import` pero en vez de requerir una solicitud HTTP, Sass tomará el archivo que quieres importar y lo combinará con el archivo que tu estás importando así puedes servir un único archivo al navegador.

Digamos que tienes un par de archivos Sass, `_reset.scss` y `base.scss`. Nosotros queremos importar `_reset.scss` en `base.scss`.

```scss
//__reset.scss
html,
body,
ul,
ol {
   margin: 0;
  padding: 0;
}

```

```scss
/* base.scss */

@import 'reset';

body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```

Nota que estamos usando `@import 'reset';` en el archivo `base.scss`. Cuando importas un archivo no necesitas incluir la extensión `.scss`. Sass es inteligente y lo descubrirá por ti. Cuando generes el CSS conseguiras:

```css
html, body, ul, ol {
  margin: 0;
  padding: 0;
}

body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```
#Mixins

Algunas cosas en CSS son un poco tediosas de escribir, especialmente con CSS3 y los muchos prefijos de navegadores que existen. Un *mixin* te deja hacer grupos de declaraciones CSS que puedes reusar a través de todo tu sitio. Inclusive puedes pasarle valores para hacer tus *mixin* más flexible. Un buen uso de a *mixin* es para prefijos de los navegadores. Aquí esta un ejemplo para `border-radius`.

```scss
@mixin border-radius($radius) {
  -webkit-border-radius: $radius;
     -moz-border-radius: $radius;
      -ms-border-radius: $radius;
          border-radius: $radius;
}

.box { @include border-radius(10px); }
```
Para crear un *mixin* usas la directiva `@mixin` y le das un nombre. Hemos llamado a nuestro *mixin* `border-radius`. También estamos usando la variable `$radius` dentro de los parentesis asì podemos pasarle el radio que deseemos. Después de que creas tu *mixin*, puedes usarlo como una declaración CSS comenzando con la directiva `@include` seguido por el nombre del *mixin*. Cuando tu CSS es generado se verá como esto:

```scss
.box {
  -webkit-border-radius: 10px;
  -moz-border-radius: 10px;
  -ms-border-radius: 10px;
  border-radius: 10px;
}

``` 

